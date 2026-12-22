# Node & Edge Property Schemas

> Complete field-level property schemas for every NodeType and key EdgeType. These eliminate the `properties: dict` black-box — each schema becomes a Pydantic model.

Sources: `sourcegraph/scip` `scip.proto` (Apache-2.0), `ericgazoni/openpyxl` `Cell` (MIT), `vitali87/code-graph-rag` `types_defs.py` + `schema.proto` (MIT).

**Convention:** line numbers are 1-based internally (openpyxl / code-graph-rag convention). Convert from SCIP's 0-based at any SCIP-import boundary.

---

## CodeSymbol — symbol taxonomy

### `kind` field: SCIP `SymbolInformation.Kind` enum (86 values)

**Adopt SCIP's enum wholesale** — do not invent a new symbol taxonomy. This is the de-facto standard covering all MVP languages. Representative values:

| Kind | ID | Applies to |
|---|---|---|
| `Function` | 17 | Python/JS/TS functions |
| `Method` | 26 | Class methods (all languages) |
| `Class` | 7 | Java/C#/Python/TS classes |
| `Interface` | 21 | Java/C#/TS interfaces |
| `Enum` | 11 | Enums |
| `EnumMember` | 12 | Enum values |
| `Type` | 54 | Type aliases |
| `TypeAlias` | 55 | Type aliases |
| `Module` | 29 | Python modules, JS modules |
| `Namespace` | 30 | C++ namespaces |
| `Package` | 35 | Java/Go packages |
| `Field` | 15 | Class fields/attributes |
| `Property` | 41 | C#/TS properties, Python @property |
| `Getter` | 18 | C# getters |
| `Setter` | 45 | C# setters |
| `Constant` | 8 | Constants |
| `Variable` | 61 | Variables |
| `Parameter` | 37 | Function parameters |
| `Macro` | 25 | C/C++ macros |
| `Struct` | 49 | C/C++/Rust structs |
| `Trait` | 53 | Rust traits |
| `Protocol` | 42 | Swift protocols |
| `StaticMethod` | 80 | Java/C# static methods |
| `AbstractMethod` | 66 | Java abstract methods |
| `Constructor` | 9 | Constructors |

Full 86-value enum in `sourcegraph/scip` `scip.proto`.

### `SymbolRole` bitset (for occurrences/edges)

| Role | Bit | Meaning |
|---|---|---|
| `Definition` | 0x1 | This is a definition site |
| `Import` | 0x2 | Import statement |
| `WriteAccess` | 0x4 | Write access |
| `ReadAccess` | 0x8 | Read access |
| `Generated` | 0x10 | Generated code |
| `Test` | 0x20 | Test code |
| `ForwardDefinition` | 0x40 | Forward declaration |

---

## Node property schemas

### CODE_SYMBOL

```python
class CodeSymbolProperties(BaseModel):
    # Identity
    name: str                              # simple/display name: "calculateTax"
    qualified_name: str                    # dotted full path: "Project.tax.VatManager.calculateTax"
    kind: str                              # SCIP Kind enum value (see above)

    # Location
    file_path: str                         # repo-relative
    start_line: int                        # 1-based
    start_column: int | None = None
    end_line: int
    end_column: int | None = None
    enclosing_symbol: str | None = None    # qualified_name of parent (for locals/nested)

    # Signature & docs
    signature: str | None = None           # "def calculateTax(amount: float, rate: float) -> float"
    docstring: str | None = None

    # Modifiers
    decorators: list[str] = []             # ["@app.route", "@staticmethod"]
    modifiers: list[str] = []              # static|abstract|final|async|override
    visibility: str | None = None          # public|protected|private|internal|package
    is_exported: bool = False
    is_abstract: bool = False
    is_static: bool = False
    is_async: bool = False

    # Type info
    return_type: str | None = None
    parameters: list[dict] = []            # [{"name": "amount", "type": "float", "default": None}]
    type_parameters: list[str] = []        # generics: ["T", "K"]

    # Hierarchy
    parent_class: str | None = None        # qualified_name of owning class (methods)
    parent_module: str | None = None       # qualified_name of owning module/file

    # Change detection
    content_hash: str | None = None
```

**Sources:** SCIP `SymbolInformation` (kind, display_name, signature_documentation, enclosing_symbol, relationships), SCIP `Occurrence.range` (start_line/end_line/columns), code-graph-rag `schema.proto` (qualified_name, name, docstring, decorators, is_exported), code-graph-rag `types_defs.py` (decorators list, path, start_line, end_line, docstring, is_property, is_macro, overrides_external).

### FILE

```python
class FileProperties(BaseModel):
    path: str                # repo-relative, '/' separator
    name: str                # basename
    extension: str           # ".py", ".ts", ".xlsx"
    language: str | None = None
    line_count: int | None = None
    byte_size: int | None = None
    encoding: str = "UTF-8"
    content_hash: str | None = None
    is_test: bool = False
    is_generated: bool = False
```

### MODULE

```python
class ModuleProperties(BaseModel):
    qualified_name: str
    name: str
    path: str
    start_line: int | None = None
    end_line: int | None = None
```

### CELL

```python
class CellProperties(BaseModel):
    # Address (openpyxl Cell.coordinate/row/column)
    address: str            # "B12"
    sheet: str              # parent worksheet title
    row: int                # 1-based
    column: str             # "B" (letter)
    column_index: int       # 2 (numeric)
    full_ref: str           # "Sheet1!B12"

    # Value & type (openpyxl data_type single-letter codes)
    value: object | None = None     # typed Python value
    data_type: str                  # 's'=string 'n'=numeric 'b'=bool 'f'=formula 'e'=error 'str'=formula-cache
    cached_value: object | None = None  # formula cached result

    # Formula
    formula: str | None = None      # "=SUM(A1:A10)" if data_type == 'f'
    is_formula: bool = False

    # Formatting
    number_format: str | None = None    # "0.00%"
    is_date: bool = False
    is_merged: bool = False
    error_code: str | None = None       # "#DIV/0!", "#REF!", "#N/A"
    hyperlink: str | None = None
    comment: str | None = None
```

**Source:** openpyxl `Cell.__slots__` = `('column','row','_value','data_type','parent','xf_index','_hyperlink_rel','merged','_comment')`, with `TYPE_STRING='s'`/`TYPE_FORMULA='f'`/`TYPE_NUMERIC='n'`/`TYPE_BOOL='b'`/`TYPE_ERROR='e'` constants.

### RANGE

```python
class RangeProperties(BaseModel):
    address: str              # "A1:C10"
    sheet: str
    full_ref: str             # "Sheet1!A1:C10"
    first_cell: str           # "A1"
    last_cell: str            # "C10"
    first_row: int
    last_row: int
    first_col: int            # numeric
    last_col: int
    first_col_letter: str     # "A"
    last_col_letter: str      # "C"
    row_count: int
    col_count: int
    is_named: bool = False    # defined name
    named_scope: str | None = None  # "workbook" | sheet name
    is_table: bool = False    # OOXML Table/ListObject
    table_name: str | None = None
    has_header: bool = True
```

### DOCUMENT_SECTION

```python
class DocumentSectionProperties(BaseModel):
    title: str
    level: int                # 1-6 (markdown heading depth)
    heading_line: int
    content_start_line: int
    content_end_line: int
    line_count: int
    content_hash: str | None = None
    slug: str | None = None          # URL-safe anchor
    parent_section: str | None = None
    section_path: list[str] = []     # ["Guide", "Setup", "Installation"]
    doc_path: str
    front_matter: dict = {}          # YAML front-matter
    child_sections: list[str] = []
    code_blocks: list[dict] = []     # [{"language": "python", "line": 42, "content": "..."}]
    links: list[str] = []
```

### API_ENDPOINT

```python
class ApiEndpointProperties(BaseModel):
    method: str                      # GET|POST|PUT|PATCH|DELETE
    path: str                        # "/api/v1/users/{id}"
    handler_ref: str | None = None   # qualified_name of handler CodeSymbol
    handler_file: str | None = None
    handler_line: int | None = None
    framework: str | None = None     # flask|fastapi|spring|express|django
    decorator: str | None = None     # "@app.route", "@RestController"
    parameters: list[dict] = []      # [{"name": "id", "in": "path", "type": "int", "required": true}]
    request_body_type: str | None = None
    response_type: str | None = None
    auth_required: bool | None = None
    status_codes: list[int] = []
    middleware: list[str] = []       # qualified_names of middleware symbols
```

### VALIDATION_RULE

```python
class ValidationRuleProperties(BaseModel):
    rule_type: str               # range|list|date|time|length|custom|formula
    expression: str | None = None
    allowed_values: list[object] = []
    min_value: object | None = None
    max_value: object | None = None
    operator: str | None = None  # between|notBetween|equal|notEqual|greaterThan|lessThan
    target_ref: str | None = None  # "Sheet1!B2:B100"
    error_message: str | None = None
    prompt_message: str | None = None
    source: str = "explicit"     # explicit (authored) | inferred (model-derived)
    confidence: float | None = None
    inferred_by: str | None = None
    reason: str | None = None
    allow_blank: bool = True
```

### CODE_CHUNK

```python
class CodeChunkProperties(BaseModel):
    content: str                          # the chunk text
    start_line: int
    end_line: int
    file_path: str | None = None
    qualified_name: str | None = None     # containing symbol
    embedding_id: str | None = None       # vector-store ID
    embedding_model: str | None = None
    parent_symbol: str | None = None
    chunk_index: int | None = None        # ordinal if symbol split into chunks
    total_chunks: int | None = None
    content_hash: str | None = None
    language: str | None = None
    token_count: int | None = None
```

---

## Edge property schemas

### CALLS

```python
class CallsEdgeProperties(BaseModel):
    call_site_line: int
    call_site_column: int | None = None
    call_site_text: str | None = None     # "obj.foo(args)"
    argument_count: int | None = None
    resolved: str = "name_based"          # "static"|"name_based"|"semantic"|"unresolved"
    confidence: float = 1.0              # <1.0 when semantic inference used
    callee_object: str | None = None
    is_virtual: bool | None = None       # dynamic dispatch (may resolve to multiple targets)
```

### COMPUTES_FROM

```python
class ComputesFromEdgeProperties(BaseModel):
    formula_text: str                     # "=SUM(A1:A10)"
    reference_type: str = "direct"        # "direct"|"range"|"named"|"indirect"|"3d"
    operand_role: str | None = None       # "argument"|"range_start"|"range_end"
    sheet: str | None = None              # for cross-sheet refs
    is_circular_risk: bool = False
```

### RELATED_TO

```python
class RelatedToEdgeProperties(BaseModel):
    confidence: float                     # 0.0-1.0
    inferred_by: str                      # model name
    inference_method: str = "llm_assertion"  # "embedding_similarity"|"llm_assertion"|"co_occurrence"|"rule"
    reason: str                           # human-readable justification
    relationship_subtype: str | None = None   # "implements_pattern"|"similar_to"|"documented_by"
    score: float | None = None           # cosine similarity if embedding-based
    created_at: str | None = None
    validated: bool = False              # human-reviewed?
```

### REFERENCES

```python
class ReferencesEdgeProperties(BaseModel):
    reference_site_line: int
    reference_kind: str | None = None     # "type_reference"|"import"|"usage"
    resolved: str = "name_based"
    confidence: float = 1.0
```

---

## code-graph-rag's complete NODE_SCHEMAS (reference)

The complete property lists code-graph-rag defines (from `types_defs.py`). sinan's schema is richer (SCIP Kind enum, Excel nodes, doc nodes), but this is the validated baseline:

```
Project:     {name}
Package:     {qualified_name, name, path, absolute_path}
Folder:      {path, name, absolute_path}
File:        {path, name, extension?, absolute_path}
Module:      {qualified_name, name, path, absolute_path, start_line?, end_line?}
Class:       {qualified_name, name, decorators[], path, start_line?, end_line?, docstring?, is_exported?}
Function:    {qualified_name, name, decorators[], path, start_line?, end_line?, docstring?, is_exported?, is_macro?}
Method:      {qualified_name, name, decorators[], path, start_line?, end_line?, docstring?, is_exported?, is_property?, overrides_external?}
Interface:   {qualified_name, name, path, decorators?, start_line?, end_line?, docstring?, is_exported?}
Enum:        {qualified_name, name, path, decorators?, start_line?, end_line?, docstring?, is_exported?}
```

## code-graph-rag's complete RELATIONSHIP_SCHEMAS (reference)

```
(Project|Package|Folder) -[:CONTAINS_PACKAGE]-> Package
(Project|Package|Folder) -[:CONTAINS_FOLDER]-> Folder
(Project|Package|Folder) -[:CONTAINS_FILE]-> File
(Project|Package|Folder) -[:CONTAINS_MODULE]-> Module
(Module|Function|Method|Class) -[:DEFINES]-> (Class|Function|Method|Enum|Interface|Type|Module)
(Class|Interface|Enum|Type) -[:DEFINES_METHOD]-> Method
Module -[:IMPORTS]-> (Module|ExternalModule)
Module -[:EXPORTS]-> (Class|Function)
(Class|Interface|Function) -[:INHERITS]-> (Class|Interface|Function|ExternalModule)
(Class|Enum) -[:IMPLEMENTS]-> (Interface|ExternalModule)
(Method|Function) -[:OVERRIDES]-> Method
(Module|Function|Method) -[:CALLS]-> (Function|Method|Enum|Type)
(Module|Function|Method) -[:REFERENCES]-> (Function|Method|Class)
(Module|Function|Method) -[:INSTANTIATES]-> Class
```

## Unique-key per node (for MERGE/upsert constraints)

```
Project: name, Package: qualified_name, File: path, Module: qualified_name,
CodeSymbol: qualified_name, Cell: full_ref, Range: full_ref,
DocumentSection: (doc_path, heading_line), ApiEndpoint: (method, path)
```
