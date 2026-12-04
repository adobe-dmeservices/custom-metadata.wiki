# Advanced Configuration: choices and vocabularies

## Flat options and filtering

| Key / path | JSON type | Meaning / absence |
|---|---|---|
| `options` | array | Choice list for Dropdown/MultiDropdown, RadioGroup, CheckboxGroup/SwitchGroup, Tags; no configured choices when absent |
| `options[].label` | string | Friendly text; otherwise the value is displayed |
| `options[].value` | string or number | Stored selection. Use strings for Lightroom portability |
| `options[].parent` | string, array of strings, or false | Allowed source values for filtering; compare stored values, not labels |
| `options[].group` | array of strings | MultiDropdown group-membership values; absent means no automatic group selection |
| `filterOptionsSource` | string | ID of the source field; absent means no source filter |
| `autoSelect` | boolean | Selects the sole filtered choice when the destination is empty; default false |
| `allowCreate` | boolean | User-defined values for MultiDropdown/Tags; default false |
| `defaultAllOptions` | boolean | JSON-only automatic selection of all options when an eligible field is empty; default false |

Options may also be a simple string/number list in CEP. Certain choice types accept JSON-encoded options for legacy compatibility; prefer actual arrays, not strings containing arrays. Lightroom choice lists require arrays and string labels/values. Child filters within a Structure must refer to siblings in the same row, not top-level fields.

Without `filterOptionsSource`, the list is not parent-filtered. With filtering enabled, give every option the matching `parent` values: absent `parent` and accepted `parent: false` are not wildcard matches. Prefer arrays for exact value matching. A `group` is selection behavior, not a visual menu section. CEP's legacy option normalization uses truthy checks, so use string choice values rather than numeric zero for reliable cross-host options.

```json
[
  {
    "id": "kind", "type": "Dropdown", "displayName": "Asset kind",
    "prefix": "demo", "namespace": "https://example.org/metadata/1.0/",
    "propertyName": "Kind", "options": ["photo", "illustration"]
  },
  {
    "id": "usage", "type": "Dropdown", "displayName": "Usage",
    "prefix": "demo", "namespace": "https://example.org/metadata/1.0/",
    "propertyName": "Usage", "dependencies": ["kind"],
    "filterOptionsSource": "kind", "autoSelect": true,
    "options": [
      {"label": "Editorial", "value": "editorial", "parent": ["photo", "illustration"]},
      {"label": "Print", "value": "print", "parent": "illustration"}
    ]
  }
]
```

## Checkbox and Switch options

Single Checkbox/Switch uses `options` as an object with `checked` / `unchecked` scalar values, for example:

```json
{"checked": "Approved", "unchecked": "Not approved"}
```

Strings, booleans, and numbers can represent these states. Preserve `false` and `0` rather than replacing them with empty strings. The editor's initial values are `"True"` and `"False"` (strings). Legacy JSON-encoded objects are accepted. Lightroom also accepts `on` / `off` aliases; prefer `checked` / `unchecked` for shared files. CheckboxGroup/SwitchGroup instead use the flat option array above and store selected values as a list.

## Linked-property values

**Set multiple values with one Label** uses a distinct schema, not `group` or `syncToFile`:

| Key / path | JSON type | Meaning |
|---|---|---|
| `linkedValues` | boolean | Enables Dropdown/MultiDropdown linked-property updates; default false |
| `valueTargets` | array of objects | Target property mappings; absent means no linked targets |
| `valueTargets[].prefix` | string | Prefix used for each option's target-value key |
| `valueTargets[].namespace` | string | Target XMP namespace URI |
| `valueTargets[].propertyName` | string | Target property name |
| `valueTargets[].altLang` | boolean | Target uses `x-default` Lang-Alt storage; default false |
| `options[]["prefix:propertyName"]` | scalar or language-value array | Value for that target, using the exact configured prefix and property name |
| Target value `[].lang`, `[].value` | strings | Language form: `x-default` is used, falling back to the first entry; not full translation selection |

```json
[
  {
    "id": "rightsPackage", "type": "Dropdown", "displayName": "Rights package",
    "prefix": "demo", "namespace": "https://example.org/metadata/1.0/",
    "propertyName": "RightsPackage", "linkedValues": true,
    "valueTargets": [
      {"prefix": "dc", "namespace": "http://purl.org/dc/elements/1.1/", "propertyName": "rights", "altLang": true},
      {"prefix": "xmpRights", "namespace": "http://ns.adobe.com/xap/1.0/rights/", "propertyName": "WebStatement"}
    ],
    "options": [
      {
        "label": "Demo editorial license", "value": "demo-editorial",
        "dc:rights": [{"lang": "x-default", "value": "Fictional editorial license"}],
        "xmpRights:WebStatement": "https://example.org/license"
      }
    ]
  }
]
```

Targets need not have their own visible field. A scalar target takes the first selected nonempty mapped value; array targets receive deduplicated mapped values. Clearing selection clears linked target values too. Review the impact before saving, especially for nonvisible properties. This feature is CEP-specific; do not assume Lightroom implements the mapping.

## Hierarchical Tags

| Key / path | JSON type | Default / meaning |
|---|---|---|
| `options.tree` | array of nodes | Vocabulary roots; default empty |
| Node `id` | string | Stable editor node identity; use unique IDs |
| Node `label` | string | Display text |
| Node `value` | string | Stored identifier |
| Node `children` | array of nodes | Child vocabulary; omit for a leaf |
| `recordHierarchyInValue` | boolean | Stores ancestor-value path when true; default false |
| `topLevelSeparator` | string | First path separator; default `\u007c` (pipe) |
| `hierarchySeparator` | string | Later path separator; default pipe |

```json
[
  {
    "id": "topics", "type": "HierarchicalTags", "displayName": "Topics",
    "prefix": "demo", "namespace": "https://example.org/metadata/1.0/",
    "propertyName": "Topics", "arrayType": "bag",
    "recordHierarchyInValue": false,
    "options": {"tree": [
      {"id": "nature", "label": "Nature", "value": "nature", "children": [
        {"id": "birds", "label": "Birds", "value": "birds"}
      ]}
    ]}
  }
]
```

This stores `"birds"` for the Birds selection, or `"nature|birds"` when hierarchy recording is enabled with default separators. The editor offers pipe, slash, backslash, and colon; `dc:subject` always uses pipe regardless of configuration.

## AEM tag vocabulary

AEMTags uses `options.namespaces`, not `options.tree`. It is an object keyed by namespace name; each entry has `title`, `name`, optional `tagID`, and a `tags` object recursively containing the same node shape. `title` is the label; `tagID` is the stored AEM identifier, with `name + ":"` as the namespace fallback.

```json
{
  "namespaces": {
    "demo": {
      "title": "Demo", "name": "demo", "tagID": "demo:",
      "tags": {
        "birds": {"title": "Birds", "name": "birds", "tagID": "demo:birds", "tags": {}}
      }
    }
  }
}
```

Place this object in an AEMTags field's `options`; use your administrator's real taxonomy instead of inventing server tags. `aemSelectedNamespaces` (array of strings) records the editor's namespace selection. `installKeywordsPanel` (boolean, defaults true) controls the editor's Bridge keyword-panel vocabulary installation side effect, not asset metadata storage. See [AEM Tags](MetadataAEMTags); no credentials belong in the View.
