# Advanced Configuration: View fields

See [the overview](Advanced-Configuration) for the array envelope and safety guidance. Unless stated otherwise, optional boolean controls are off when absent. An editor-created View can explicitly serialize defaults that an older View omits.

## Identity and metadata mapping

| Key | JSON type | Meaning / absence behavior |
|---|---|---|
| `id` | string or number | Required, nonempty and unique; prefer strings throughout a View |
| `type` | string | Required, case-sensitive renderer identifier; see list below |
| `displayName` | string | Field label; use an explicit readable label |
| `label` | string | Legacy Lightroom fallback when `displayName` is absent; not a replacement for CEP `displayName` |
| `namespace` | string | Namespace URI; required for ordinary metadata fields and Structures |
| `prefix` | string | Matching XMP prefix; supply it for serialization and references even where load validation does not require it |
| `propertyName` | string | Stored property name, not the display label; required for ordinary metadata fields |
| `readOnly` | boolean | Prevents user editing where supported; file/source restrictions can force read-only regardless |
| `disabled` | boolean | Accepted existing field flag; runtime dependency/file checks can override it, so not a permanent access-control mechanism |
| `hidden` | boolean | CEP rendering suppression; not the `Hidden` field type and not a guarantee that metadata is excluded from reading/writing |
| `required` | boolean | Accepted by CEP validator, but no general required-value enforcement is established in 2.0.31 |

Ordinary property names should be valid XMP names. Use the editor to handle names with spaces rather than placing display labels into `propertyName`. Specialized, informational, and layout types use the mappings in [their reference](Advanced-Configuration-Specialized), not a universal XMP requirement.

Validation follows the field type and its supported controls (for example numeric bounds and URL formatting). There is no documented general-purpose regex/schema/rules-engine key for View fields. Editor form descriptors such as `customRules` are not authored View validation settings; `required` acceptance alone does not enforce mandatory metadata.

Current type identifiers: `Text`, `MultiText`, `AltLangText`, `MultiAltLang`, `Number`, `MultiNumber`, `Date`, `MultiDate`, `Dropdown`, `MultiDropdown`, `Checkbox`, `CheckboxGroup`, `Switch`, `SwitchGroup`, `RadioGroup`, `Tags`, `HierarchicalTags`, `Structure`, `Table`, `Calc`, `Hidden`, `URL`, `MultiURL`, `Clip`, `CameraMetadata`, `OfficeMetadata`, `ImageRegions`, `AEMTags`, `AEMSmartTags`, `AITitle`, `AIDescription`, `AIKeywords`, `Map`, `FileHistory`, `Links`, `Fonts`, `SwatchGroups`, `PlateNames`, `Divider`, `Subsection`. The configured `Search` field is handled by the search wrapper rather than the ordinary field factory. Unknown type strings are not a way to add a new renderer.

## Presentation and arrays

| Key | JSON type | Applicability / default |
|---|---|---|
| `customToolTip` | string | Help shown on supported field labels; absent means no custom help |
| `customDefaultText` | string | Custom placeholder, not a stored default value |
| `multiLine` | boolean | Text and URL families, Calculation output; false by default |
| `maxLines` | positive integer | JSON-only multiline height control; Text defaults to 16 lines. URL/Calc read it but have no equivalent explicit default; avoid relying on it for a character limit |
| `arrayType` | string | `bag` (unordered), `seq` (ordered), or `alt` (alternative). Choose according to the metadata schema, not appearance |
| `orientation` | string | `horizontal` (default) or `vertical` for Radio/Checkbox/Switch groups |
| `sectionLink` | string | Optional link URL on Divider/Subsection; absent means heading only |
| `hideWhenEmpty` | boolean | Informational fields and Image Regions; absent/false leaves the empty-state display |
| `mapHeight` | number | Preview height for Map/Image Regions; see [specialized reference](Advanced-Configuration-Specialized) |

Editor defaults use Bag for MultiText, MultiNumber, MultiURL, MultiDropdown, Tags, HierarchicalTags, and array Structures; MultiDate and Table use Sequence. Specify the array type explicitly in authored configurations. `alt` is accepted but is not a substitute for enabling language-alternative handling.

## Language alternatives

| Key | JSON type | Behavior |
|---|---|---|
| `altLangEnabled` | boolean | Enables the full language-alternative UI/model for eligible text fields |
| `altLang` | array of strings | Configured language codes (for example `["en","fr"]`); empty array adds no extra configured locales |
| `altLangDefault` | string | Default locale, normally `x-default`; use a valid locale code when choosing another |
| `altLangDefaultOnly` | boolean | Opt-in single-value control with `x-default` Lang-Alt storage; takes priority over full locale handling |

Full text language alternatives can also be represented by `AltLangText` / `MultiAltLang`; use `altLangEnabled: true` with ordinary single-value text language editing. MultiText with language alternatives is handled as a list of language-alternative values. An ordinary Text field can also display as MultiText when its existing metadata value is an array; choosing Text does not convert that array to a scalar. CEP also accepts a legacy string `altLang`, but an array is the portable authored representation, particularly for Lightroom.

The editor offers `altLangDefaultOnly` for Checkbox, Date, Dropdown, Number, RadioGroup, Switch, and URL, including appropriate Structure children. It does not provide a full locale accordion for those controls. Do not extrapolate the setting to Office or embedded QuickTime properties. See [language storage and merging](Language-Alternative-Support).

## Numeric controls

For Number/MultiNumber, with reduced controls in Table Number columns:

| Key | JSON type | Behavior / default |
|---|---|---|
| `decimal` | boolean | Allows decimal digits; default false (integer entry) |
| `minimumValue` | number or null | Lower bound; absent/null means no configured bound |
| `maximumValue` | number or null | Upper bound; absent/null means no configured bound |
| `increment` | positive number | Step; default 1; fractional steps need decimal mode |
| `prependZeroes` | boolean | Leading-zero entry mode; default false. Width is based on maximum value, not a separate padding-count key |
| `rational` | boolean | Converts EXIF `n/d` values to decimals for display and back on edit; default false |
| `rationalPrecision` | integer 0-10 or null | Rational display precision; absent/null leaves full precision |
| `unit` | string | Display-only unit; default empty |

Leading-zero mode needs a finite nonnegative `maximumValue` to determine width; it stores padded digit text. The editor makes it incompatible with decimal/rational mode; do not enable contradictory flags manually. Rational mode uses its own numeric validity path, so do not assume ordinary min/max validation applies identically. Table numeric columns support rational/precision/unit formatting but not every standalone Number option. Lightroom numeric formatting is partial; do not assume all CEP flags are honored.

## Date and time controls

For ordinary Date/MultiDate:

| Key | JSON type | Behavior / default |
|---|---|---|
| `hideTime` | string | `datetime` (default), `date`, or `time` |
| `dateFormat` | string | Date display/entry format tokens; default `YYYY-MM-DD` |
| `timeFormat` | string | Time display/entry format tokens; default `hh:mm a` |
| `useSystemTimezone` | boolean | Display in the computer's timezone; default false |
| `showTimezone` | boolean | Show the entry timezone selector; default false |
| `defaultTimezone` | string | Default zone for entries, normally an IANA zone such as `Europe/Paris`; default `UTC` |

Use the editor's zone list and unambiguous formats. Display timezone and entry interpretation are separate; an ISO timestamp's offset is not a date-format token. These flags are not Office date settings or a promise of equivalent Lightroom controls. See [Dates](MetadataDate).
