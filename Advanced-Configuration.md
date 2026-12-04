# Advanced Configuration

This reference describes user-authored JSON for Custom Metadata Panel **2.0.31**. Start with the View Editor and export a working View before editing JSON. Keep a backup and try changes on copies of assets. An accepted JSON property is not necessarily implemented in every renderer or host.

| Reference | Contents |
|---|---|
| [View fields](Advanced-Configuration-Fields) | Envelope, IDs, type identifiers, XMP mapping, common presentation, language alternatives, numeric and date controls |
| [Choices and vocabularies](Advanced-Configuration-Choices) | Options, filtering, groups, linked-property mappings, hierarchical and AEM tag trees |
| [Compound fields and synchronization](Advanced-Configuration-Compound) | Structures, Tables, Calculation, Hidden, dependencies, synchronization, Premiere clip links |
| [Specialized metadata](Advanced-Configuration-Specialized) | Image Regions, Quicktime atoms, Office properties, AEM AI and content dates, informational fields |
| [Tabs, settings, and Presets](Advanced-Configuration-Tabs-and-Presets) | Separate settings envelope, remote View locations, Preset versions and selective application |

## A minimal View

A View file is a JSON **array of field objects**, not an object containing `fields`, `views`, or a version number:

```json
[
  {
    "id": "description",
    "type": "Text",
    "displayName": "Description",
    "prefix": "dc",
    "namespace": "http://purl.org/dc/elements/1.1/",
    "propertyName": "description",
    "altLangEnabled": true,
    "altLangDefault": "x-default",
    "altLang": ["en", "fr"],
    "multiLine": true
  }
]
```

Field order determines form order. IDs are references within a View; they are not XMP property names. Use unique nonempty string IDs throughout the View, including children. 2.0.31 also accepts numeric IDs, but strings avoid reference-type mismatches. Lightroom sanitizes IDs for catalog keys, so avoid IDs that differ only in punctuation.

## Validation and compatibility

Missing IDs can be repaired in the View Editor; repairs persist only after saving. A malformed child causes its entire Structure/Table to be skipped during recovery. Supported nesting is limited to 32 levels. See [View recovery](Troubleshooting-Views).

The reference distinguishes current authored controls, legacy representations, and accepted-but-inactive keys. It covers the configuration discovered in the 2.0.31 validator, editor serialization, models, runtime reads, specialized renderers, host integration, examples, and test fixtures. It does **not** define arbitrary React props, build settings, credentials, external service configuration, or private implementation state as a public configuration API.

Unknown keys may survive a load/save because validation is not a closed schema. That is not evidence of support. In particular, do not author `xmpObj`, `multiVal`, `validationState`, `customPlaceholder`, `isUnsupported`, `forceReadOnly`, `propertyExists`, `errorMessage`, `parentID`, callbacks, caches, or transient `value` as View configuration. Values belong to asset metadata or Presets.

Legacy example keys `charCount` and `charLimit` are not active character-count/length controls in the 2.0.31 field renderers. `required` is accepted as a boolean by CEP validation, but is not a general mandatory-value enforcement switch; use documented dependencies and verify your workflow. A legacy `table.columns` lookup used by property catalogs does not replace the supported Table schema `columns.fields`.

Examples here are authored configuration, not copies of private source. They use standard metadata identifiers or fictional `https://example.org/metadata/1.0/` properties. JSON validity and configuration shape do not prove a host can write the associated metadata. See [field compatibility](Field-Types-and-Compatibility) and the separate [Lightroom limitations](Custom-Metadata-Panel-in-Lightroom-Classic).
