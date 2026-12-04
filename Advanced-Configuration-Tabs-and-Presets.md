# Advanced Configuration: Tabs, settings, and Presets

These JSON documents are **not Views**. Keep them separate from a View's field array, and prefer the Tab Manager, Preferences, and Preset editor over direct settings edits.

## Tabs and settings

The CEP settings envelope is an object containing `views`, an ordered array of Tab descriptors:

| Key / path | JSON type | Meaning / default |
|---|---|---|
| `views` | array of objects | Required configured Tabs; order determines display order |
| `views[].id` | string or number | Tab identity; retain stable IDs |
| `views[].view_name` | string | Tab label |
| `views[].view_template_location_type` | string | `local` for a filesystem path; `network` for a URL |
| `views[].view_template_path` | string | Local path or direct JSON URL matching location type |
| `contextual_menus` | object | Contextual-menu preference |
| `contextual_menus.display` | boolean | Enable system contextual menus; fresh CEP defaults enable them |
| `contextual_menus.version` | string | Application-maintained preference version; retain rather than using it as a feature flag |
| `whats_new` | object | What's New preference |
| `whats_new.display` | boolean | Request display at next launch |
| `whats_new.version` | string | Application-maintained last version; do not use it to select a View schema |
| `hideUnsupportedProperties` | boolean | Hide unsupported fields; default false (disable instead) |

```json
{
  "views": [
    {"id": 1, "view_name": "Local demo", "view_template_location_type": "local",
     "view_template_path": "{user_documents}/Metadata/demo-view.json"},
    {"id": 2, "view_name": "Shared demo", "view_template_location_type": "network",
     "view_template_path": "https://example.org/metadata/demo-view.json"}
  ],
  "hideUnsupportedProperties": false
}
```

The sample URL is fictional and must be replaced with a reachable JSON resource. CEP recognizes leading path tokens `{default}` (bundled configs), `{user_data}`, and `{user_documents}`. Lightroom also resolves these tokens using its application-support/Documents locations and discovered CEP installation. `{default}` fails when the bundled config cannot be found; it is not permission to substitute another template. Confirm resolved paths in Plugin Manager for cross-host deployment.

A filesystem network share is still a **local** path; `network` means HTTP(S) JSON, not SMB/UNC. Do not put credentials in the URL or View. Remote Views cannot be edited in place in the CEP editor: save a local copy, edit it, and publish it through your organization's normal hosting process. Lightroom 2.0.31 fetches on each load, with no cache or silent fallback.

Legacy settings with top-level `view_template_location_type` / `view_template_path` (instead of `views`) can be migrated to a single Tab by CEP. New configurations should use `views`. Font scaling and Lightroom window preferences are separate application preferences, not extra View field keys.

## Presets

A Preset stores **values**, not controls or field definitions. Current individual Preset JSON:

```json
{
  "name": "Fictional editorial preset",
  "version": 3,
  "presets": {
    "http://purl.org/dc/elements/1.1/:description": {
      "apply": true,
      "value": [{"lang": "x-default", "value": "Fictional demonstration asset"}]
    },
    "http://purl.org/dc/elements/1.1/:subject": {
      "apply": false,
      "value": ["demonstration", "editorial"]
    }
  }
}
```

| Key / path | JSON type | Meaning |
|---|---|---|
| `name` | string | Unique Preset name in the stored list |
| `version` | integer | Current format 3; older versions use legacy value shapes |
| `presets` | object | Map of property paths to entries |
| `presets[path].apply` | boolean | Apply this property when true; absent defaults true in version 3; false retains the destination's existing value |
| `presets[path].value` | metadata value | String, number, boolean, array, or object appropriate to the mapped property/model; not a View field |
| Lang-Alt value `[].lang`, `[].value` | strings | Language code and text, as in the example |

Ordinary path keys concatenate **namespace URI + colon + property name**, including a namespace URI's trailing slash. Office paths use `office:officeProperty`; embedded Quicktime paths use `camera:quickTimeAtom`. Structure children use the parent path followed by `/prefix:childProperty`; repeated structures contain arrays of child maps. Current Table presets store each independent column property separately. Export a working compound Preset to preserve its exact shape.

The on-disk Preset list is an array of individual Preset objects. An exported individual Preset is the object shown above, not a View array.

Before version 3, entries are raw metadata values and all contained applicable properties are applied. Legacy field-ID paths and legacy Table column representations can require migration using the original View; unresolved legacy properties must be converted before saving. Do not wrap old entries in version-3 objects without also migrating their paths and metadata shapes.

Only properties applicable to the current accepted View are applied. Checked inclusion is not permission to write unsupported/read-only metadata. Lightroom applies Presets to the form for review before save. See [Preset workflow](Metadata-Presets).
