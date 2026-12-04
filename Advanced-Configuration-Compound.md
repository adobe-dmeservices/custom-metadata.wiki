# Advanced Configuration: compound fields and synchronization

## Structures

| Key / path | JSON type | Meaning / default |
|---|---|---|
| `structure` | object | Structure configuration |
| `structure.fields` | array of field objects | Required child definitions, recursively using the View field schema |
| `structure.isArray` | boolean | Repeated structures when true; editor default false |
| `structure.shouldOverwrite` | boolean | Defaults true in the editor and ordinary host write path: overwrite the configured structure on save; false requests preserve/merge behavior |
| `arrayType` | string | Order of repeated structures; editor default `bag` |

Be explicit about overwrite behavior; preserving unknown children is not the same as exposing them as editable fields. Keep child metadata names and namespace mappings faithful to the schema. Dependencies and choice filtering must be scoped to the row. A malformed child skips the whole compound field during recovery.

```json
[
  {
    "id": "contacts", "type": "Structure", "displayName": "Demo contacts",
    "prefix": "demo", "namespace": "https://example.org/metadata/1.0/",
    "propertyName": "Contacts", "arrayType": "bag",
    "structure": {"isArray": true, "shouldOverwrite": true, "fields": [
      {"id": "contactName", "type": "Text", "displayName": "Name",
       "prefix": "demo", "namespace": "https://example.org/metadata/1.0/",
       "propertyName": "Name"}
    ]}
  }
]
```

Lightroom has its own Structure mapping and partial editing behavior. Do not assume nested arrays, overwrite settings, or every child control behave identically to CEP; test shared Views in the intended applications.

## Tables

A Table correlates **independent array properties**, not one array of XMP structures.

| Key / path | JSON type | Meaning / default |
|---|---|---|
| `columns` | object | Table column container |
| `columns.fields` | array of field objects | Required column definitions; Text, Number, Dropdown |
| `arrayType` | string | `seq` by default; prefer ordered arrays for correlated rows |
| `minRows` | nonnegative integer | Minimum visible rows; absence/-1 means no minimum |
| `maxRows` | nonnegative integer | Restricts adding rows; absence/-1 means no limit, not automatic truncation of existing metadata |
| `rowLegends` | array | Row labels; strings or objects with a string `value`; absent means none |

Each column supplies its own `id`, `type`, `displayName`, `prefix`, `namespace`, and `propertyName`. Number columns can use `rational`, `rationalPrecision`, and `unit`. Text columns do not provide full language-alternative editing. Column arrays are padded for display to align row counts. Bag arrays do not promise ordering in other metadata tools.

```json
[
  {
    "id": "measurements", "type": "Table", "displayName": "Demo measurements",
    "arrayType": "seq", "minRows": 1, "maxRows": 3,
    "rowLegends": [{"value": "Primary"}, {"value": "Secondary"}],
    "columns": {"fields": [
      {"id": "measurementLabel", "type": "Text", "displayName": "Label",
       "prefix": "demo", "namespace": "https://example.org/metadata/1.0/",
       "propertyName": "MeasurementLabels"},
      {"id": "measurementValue", "type": "Number", "displayName": "Value",
       "prefix": "demo", "namespace": "https://example.org/metadata/1.0/",
       "propertyName": "MeasurementValues", "rational": true, "rationalPrecision": 2, "unit": "mm"}
    ]}
  }
]
```

`columns.fields` is the supported current envelope. A catalog's legacy `table.columns` lookup does not establish a runnable alternative Table schema. Tables are not supported in Lightroom Classic.

## Calculation

| Key | JSON type | Behavior / default |
|---|---|---|
| `calcValue` | nonempty string | Formula/text template; no valid formula when absent |
| `mathCalc` | boolean | Math when true; String when absent/false |
| `isDegrees` | boolean | Degrees when true; Radians when absent/false |

The output field uses ordinary destination XMP mapping. References use `{prefix:propertyName}`, or `{QT:atom}` for QuickTime; they are not IDs. The editor currently inserts XMP and QuickTime references. An Office-prefetch code path is not proof of an implemented `{OFFICE:...}` evaluator; do not use it as a supported reference grammar.

```json
[
  {
    "id": "quantity", "type": "Number", "displayName": "Quantity",
    "prefix": "demo", "namespace": "https://example.org/metadata/1.0/", "propertyName": "Quantity"
  },
  {
    "id": "doubleQuantity", "type": "Calc", "displayName": "Double quantity",
    "prefix": "demo", "namespace": "https://example.org/metadata/1.0/", "propertyName": "DoubleQuantity",
    "calcValue": "{demo:Quantity} * 2", "mathCalc": true, "isDegrees": false
  }
]
```

Missing inputs produce a missing-values state. Evaluation has edge cases in 2.0.31, including numeric zero inputs and reference-free Math expressions; verify results on representative values rather than assuming a general-purpose expression engine. The result is derived/read-only and may stage a metadata change. No Calculation engine is provided in Lightroom.

## Dependencies and synchronization

| Key / path | JSON type | Behavior / default |
|---|---|---|
| `dependencies` | array of string IDs | Fields that must have values before this field is enabled; absent/empty array/legacy empty string means none |
| `syncToFile` | array of objects | Source-to-target synchronization definitions; default empty; legacy single object is normalized by CEP |
| `syncToFile[].fileFieldId` | string ID | Destination field in the same View |
| `syncToFile[].enabled` | boolean | Whether the link is active; editor initializes true |
| `linkToFile` | object | Premiere Clip-to-file field link; omit when not linking; legacy array representation is also normalized by CEP |
| `linkToFile.fileFieldId` | string ID | File metadata target (Text or Dropdown in the editor) |
| `linkToFile.enabled` | boolean | Initial link state; editor initializes false |
| `clipType` | integer | Premiere Clip data type: 0 Integer, 1 Real, 2 String, 3 Boolean |

These are different mechanisms. `linkToFile` is a Premiere Pro Clip linkage, `syncToFile` is synchronization between View fields, and `linkedValues` is an option-to-property mapping. None points to an arbitrary file path.

```json
[
  {
    "id": "publicCode", "type": "Text", "displayName": "Public code",
    "prefix": "demo", "namespace": "https://example.org/metadata/1.0/", "propertyName": "PublicCode",
    "syncToFile": [{"fileFieldId": "archiveCode", "enabled": true}]
  },
  {
    "id": "archiveCode", "type": "Hidden", "displayName": "Archive code",
    "prefix": "demo", "namespace": "https://example.org/metadata/1.0/", "propertyName": "ArchiveCode"
  }
]
```

Use same-type or Hidden targets, with compatible language settings; avoid self-links, cycles, multiply owned targets, and cross-Structure links that the editor disallows. Hidden adopts the source shape, including arrays. Dependencies are enablement rules, not general JSON validation expressions or required-field enforcement. Do not assume these CEP links run in Lightroom; Hidden and Clip are excluded there.
