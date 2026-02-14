# JSON Schema → DuckDB Type Converter: Implementation Plan

## Goal

Add a function that converts a JSON Schema (Draft-07) into DuckDB types, producing output compatible with `read_json(columns={...})`. The generated types MUST be equal to or looser than what the JSON Schema describes.

## Output Data Structure

```cpp
// extension/json/include/json_schema.hpp

struct JsonSchemaConversionResult {
    vector<string> names;
    vector<LogicalType> types;
    vector<bool> nullable;  // per top-level column only
};
```

Three parallel vectors. Matches DuckDB's existing reader pattern (`names` + `types`), with `nullable` added for future `CREATE TABLE` support.

## Type Mapping (JSON Schema Draft-07 → DuckDB)

### Primitive types

| JSON Schema | DuckDB Type |
|---|---|
| `"type": "string"` | `VARCHAR` |
| `"type": "string", "format": "date"` | `DATE` |
| `"type": "string", "format": "date-time"` | `TIMESTAMP` |
| `"type": "string", "format": "time"` | `TIME` |
| `"type": "string", "format": "uuid"` | `UUID` |
| `"type": "string", "format": <other>` | `VARCHAR` |
| `"type": "integer"` | `BIGINT` |
| `"type": "number"` | `DOUBLE` |
| `"type": "boolean"` | `BOOLEAN` |
| `"type": "null"` | `SQLNULL` |

### Compound types

| JSON Schema | DuckDB Type |
|---|---|
| `"type": "object", "properties": {...}` | `STRUCT(...)` |
| `"type": "object", "additionalProperties": <schema>` (no `properties`) | `MAP(VARCHAR, <type>)` |
| `"type": "object"` (bare, no properties/additionalProperties) | `JSON` |
| `"type": "array", "items": <schema>` | `LIST(<type>)` |
| `"type": "array", "items": [<s1>, <s2>, ...]` | `STRUCT(c0 <t1>, c1 <t2>, ...)` (tuple) |
| `"type": "array"` (bare, no items) | `LIST(JSON)` |

### Special constructs

| JSON Schema | DuckDB Type |
|---|---|
| `"enum": ["a", "b", "c"]` (all strings) | `ENUM('a', 'b', 'c')` |
| `"enum": [1, 2, "x"]` (mixed) | `JSON` |
| `"const": <value>` | Type inferred from value |
| `"$ref": "#/definitions/X"` | Resolve and recurse |
| `true` (boolean schema) | `JSON` |
| `false` (boolean schema) | `JSON` (never matches, but we can't express that) |

### Nullability

- `"type": ["string", "null"]` → type=`VARCHAR`, nullable=`true`
- `"type": "string"` in `required` array → nullable=`false`
- `"type": "string"` NOT in `required` → nullable=`true` (field may be absent)

### Combinators

| JSON Schema | DuckDB Type |
|---|---|
| `"allOf": [s1, s2, ...]` | Merge schemas (combine properties, intersect types) |
| `"oneOf": [s1, s2, ...]` (distinct types) | `UNION(c0 <t1>, c1 <t2>, ...)` |
| `"oneOf": [s1, s2, ...]` (same base type) | Fallback to common ancestor or `JSON` |
| `"anyOf": [s1, s2, ...]` | Same strategy as `oneOf` |
| `"not": <schema>` | Ignore (can't express negation in types) |
| `"if"/"then"/"else"` | Ignore (can't express conditionally) |

## Implementation Steps

### Step 1: Create header with result struct and converter declaration

**File**: `extension/json/include/json_schema.hpp`

- Define `JsonSchemaConversionResult` struct (names, types, nullable vectors)
- Declare converter entry point: `JsonSchemaConversionResult ConvertJsonSchema(const string &schema_json, ClientContext &context)`

### Step 2: Implement the core converter

**File**: `extension/json/json_functions/json_schema.cpp`

Internal architecture:

```
ConvertJsonSchema(schema_string)
  ├── Parse JSON with yyjson
  ├── Build ref resolution context from "definitions"
  └── ConvertSchemaObject(root_val, ref_context)
        ├── If $ref → resolve and recurse
        ├── If allOf → merge and recurse
        ├── If oneOf/anyOf → try UNION, fallback JSON
        ├── If enum → ENUM (all strings) or JSON
        ├── If const → infer type from value
        ├── If type is array → pick non-null type, mark nullable
        ├── Switch on type:
        │   ├── "string" → check format, return DATE/TIMESTAMP/TIME/UUID/VARCHAR
        │   ├── "integer" → BIGINT
        │   ├── "number" → DOUBLE
        │   ├── "boolean" → BOOLEAN
        │   ├── "null" → SQLNULL
        │   ├── "object" → ConvertObjectSchema()
        │   │     ├── Has properties → STRUCT (recurse per property)
        │   │     ├── Has additionalProperties only → MAP
        │   │     └── Bare → JSON
        │   └── "array" → ConvertArraySchema()
        │         ├── items is schema → LIST (recurse)
        │         ├── items is array → STRUCT tuple (recurse each)
        │         └── No items → LIST(JSON)
        └── No type keyword → infer from other keywords or JSON
```

Key internal details:

**$ref resolution:**
- On entry, scan root for `"definitions"` (or `"$defs"`) object
- Store as `unordered_map<string, yyjson_val*>` mapping definition name → schema node
- When `$ref` encountered, parse the JSON pointer (`#/definitions/Foo`), look up in map
- Track visited refs to detect circular references → fallback to `JSON` on cycle

**allOf merging:**
- Collect all `properties` from each sub-schema into one merged property map
- Collect all `required` arrays into one merged set
- If type conflicts exist between sub-schemas, fallback to `JSON`

**oneOf/anyOf → UNION:**
- Recurse each sub-schema to get its LogicalType
- Filter out `SQLNULL` entries (those are just nullability)
- If all remaining types are distinct → `UNION(c0 <t1>, c1 <t2>, ...)`
- If types overlap or merge is complex → `JSON`

**Top-level conversion (root must be object with properties):**
- The root schema must be `"type": "object"` with `"properties"`
- Each property name → `names[i]`
- Each property schema → recurse → `types[i]`
- If property name is in root `"required"` array → `nullable[i] = false`, else `true`
- If property type includes `"null"` → `nullable[i] = true` regardless of `required`

### Step 3: Register a scalar SQL function

**Modify**: `extension/json/include/json_functions.hpp` — add `GetJsonSchemaFunction()` declaration

**Modify**: `extension/json/json_functions.cpp` — register in `GetScalarFunctions()`

**Function signature**:
```sql
json_schema_to_structure(schema VARCHAR) → JSON
```

Returns a JSON object in the same format as `json_structure()` output, suitable for use with `json_transform()` or as a reference for `read_json(columns={...})`.

Example:
```sql
SELECT json_schema_to_structure('{"type":"object","properties":{"id":{"type":"integer"},"name":{"type":"string"},"created_at":{"type":"string","format":"date-time"}}}');
-- Returns: {"id":"BIGINT","name":"VARCHAR","created_at":"TIMESTAMP"}
```

Implementation: call `ConvertJsonSchema()`, then serialize the result `names`+`types` into a JSON object string where each key is the column name and each value is the type name string.

### Step 4: Add `json_schema` parameter to `read_json`

**Modify**: `extension/json/json_multi_file_info.cpp` — in `ParseOption()`, handle new `"json_schema"` option

When `json_schema` is provided:
- Call `ConvertJsonSchema()` on the schema string
- Populate `options.name_list` and `options.sql_type_list` from the result
- Set `options.auto_detect = false` (schema is authoritative)
- Store `nullable` for potential future `CREATE TABLE AS` use

This allows:
```sql
SELECT * FROM read_json('data.json', json_schema='{"type":"object","properties":{"id":{"type":"integer"}}}');
```

### Step 5: Add to build system

**Modify**: `extension/json/json_functions/CMakeLists.txt` — add `json_schema.cpp`

### Step 6: Tests

**File**: `test/sql/json/scalar/test_json_schema.test`

Test categories:

1. **Primitive types**: string, integer, number, boolean, null → correct LogicalType
2. **String formats**: date, date-time, time, uuid, unknown format → correct types
3. **Objects**: properties → STRUCT, additionalProperties → MAP, bare → JSON
4. **Arrays**: items schema → LIST, tuple items → STRUCT, bare → LIST(JSON)
5. **Nullability**: type array with null, required vs optional fields
6. **Enums**: all-string enum → ENUM, mixed enum → JSON
7. **$ref / definitions**: simple ref, nested ref, circular ref → JSON fallback
8. **Combinators**: allOf merge, oneOf → UNION, anyOf → UNION, not → ignored
9. **Nested schemas**: object with nested objects, arrays of objects, etc.
10. **read_json integration**: read actual JSON files using `json_schema` parameter, verify types match
11. **Real-world schemas**: a realistic schema with $ref, nested objects, enums, etc.
12. **Error cases**: invalid JSON, missing type, non-object root schema

## Files Changed (Summary)

| File | Action |
|---|---|
| `extension/json/include/json_schema.hpp` | **Create** — result struct + converter declaration |
| `extension/json/json_functions/json_schema.cpp` | **Create** — converter implementation + SQL function |
| `extension/json/include/json_functions.hpp` | **Modify** — add `GetJsonSchemaFunction()` |
| `extension/json/json_functions.cpp` | **Modify** — register function |
| `extension/json/json_functions/CMakeLists.txt` | **Modify** — add source file |
| `extension/json/json_multi_file_info.cpp` | **Modify** — add `json_schema` parameter handling |
| `test/sql/json/scalar/test_json_schema.test` | **Create** — tests |

## Design Decisions

1. **Draft-07 only** — `definitions` not `$defs`, `items` array for tuples not `prefixItems`, `exclusiveMinimum` is numeric not boolean.
2. **No constraints** — no CHECK constraints, no nested NOT NULL. Just types + top-level nullable. Constraints are a future PR.
3. **Root must be object** — the converter expects the root schema to describe an object with properties (since we're producing table columns). Other root types are an error.
4. **Circular $ref → JSON** — if we detect a cycle during resolution, that subtree becomes `JSON` type.
5. **Unknown constructs → JSON** — anything we can't map precisely becomes `JSON`, which is always safe (looser than any schema).
6. **UNION for oneOf/anyOf** — only when member types are distinct. Otherwise fall back to JSON.
7. **No remote $ref** — only local `#/definitions/...` references. Remote `http://...` refs are not supported.
