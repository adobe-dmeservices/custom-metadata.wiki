# Advanced Configuration: specialized metadata

See [field compatibility](Field-Types-and-Compatibility). Configuration does not bypass host/file limitations, locks, or server permissions.

## Quicktime Metadata

Use `type: "CameraMetadata"` with the following keys:

| Key | JSON type | Behavior / default |
|---|---|---|
| `quickTimeAtom` | string | Required embedded-property identifier; [all 16 choices and mappings](MetadataQuickTime) |
| `displayAsStars` | boolean | Star display for Image Rating; false when absent |
| `starsMinValue` | number | Star scale minimum; default 0 |
| `starsMaxValue` | number | Star scale maximum; default 100; must exceed minimum |
| `starsCount` | positive integer | Star count; default 5 |
| `syncToXMP` | boolean | Writes the fixed atom-to-XMP mapping on save; false when absent |

```json
[
  {"id": "videoRating", "type": "CameraMetadata", "displayName": "Video rating",
   "quickTimeAtom": "urat", "displayAsStars": true, "starsMinValue": 0,
   "starsMaxValue": 100, "starsCount": 5, "syncToXMP": true}
]
```

No ordinary XMP mapping is required for the embedded source. Custom star-display settings do not change the fixed 0-100 to 0-5 XMP rating conversion. Supported scope is MP4/MOV, not Lightroom.

## Office Document Metadata

| Key | JSON type | Behavior / default |
|---|---|---|
| `officeProperty` | string | Required Office property identifier below; custom property uses `custom_` followed by its nonempty actual name |
| `customPropertyType` | string | `string` (default), `integer`, `float`, `date`, `boolean`; applies to custom properties |
| `customPropertyName` | string | Editor form name input; the effective persisted mapping is `officeProperty: "custom_Name"`, not this key alone |

Core identifiers: `title`, `subject`, `creator`, `description`, `keywords`, `category`, `lastModifiedBy`, `revision`, `created`, `modified`. App identifiers: `company`, `manager`, `application`. Custom: `custom_YourName`.

```json
[
  {"id": "officeApproved", "type": "OfficeMetadata", "displayName": "Review approved",
   "officeProperty": "custom_ReviewApproved", "customPropertyType": "boolean"},
  {"id": "officeCreated", "type": "OfficeMetadata", "displayName": "Created",
   "officeProperty": "created", "readOnly": true}
]
```

Custom type identifiers describe Office storage, not general JSON field types. Date edits submit a calendar date with `T10:00:00Z`; full timestamp preservation is not guaranteed. Set read-only explicitly for system-maintained fields. See [Office cautions](MetadataOffice); scope is DOCX/XLSX/PPTX, not legacy Office or Lightroom.

## Image Regions

Use `type: "ImageRegions"`, `prefix: "Iptc4xmpExt"`, `namespace: "http://iptc.org/std/Iptc4xmpExt/2008-02-29/"`, `propertyName: "ImageRegion"`, `arrayType: "bag"`, and `structure` with `isArray: true`, `shouldOverwrite: true`, and `fields`. The editor populates required region children. Export from the editor rather than constructing a partial required-field definition.

| Key | JSON type | Behavior / default |
|---|---|---|
| `convertMWGRegions` | boolean | Convert MWG-origin regions to IPTC on save; default true |
| `structure.fields` | array of field objects | Region details and additional properties |
| `mapHeight` | number | Preview maximum height; default 320 pixels, constrained to 120-800 |
| `hideWhenEmpty` | boolean | Hide an empty region display where appropriate; default false |

Required mappings include `RegionBoundary`, `rId`, `Name`, `rCtype`, and `rRole`. Boundary children use `rbShape` (`rectangle`, `circle`, `polygon`), `rbUnit` (`relative`, `pixel`), `rbX`, `rbY`, `rbW`, `rbH`, `rbRx`, and ordered `rbVertices` structures containing `rbX`/`rbY`. Content-type and role children contain localized `Name`. These are standard IPTC metadata names, not additional top-level configuration flags.

A legacy Structure addressing the same IPTC ImageRegion property is recognized as Image Regions by the editor. Viewing alone does not convert MWG data. Do not infer page/video-timeline support or Lightroom support. See [Image Regions](MetadataImageRegions).

## AEM

`AEMTags` uses the taxonomy keys in [choices and vocabularies](Advanced-Configuration-Choices), with `prefix: "cq"`, `namespace: "http://www.day.com/jcr/cq/1.0"`, and `propertyName: "tags"` as editor defaults.

`AITitle`, `AIDescription`, `AIKeywords`, and `AEMSmartTags` need `id`, `type`, and `displayName`; their source/destination mappings are fixed. They do not accept a configurable AI generation prompt or arbitrary promotion target. Include the destination XMP field in the View. See [AEM AI promotion](MetadataAEMAI).

For AEM content-level dates use the reserved `jcrContent` prefix and `onTime` / `offTime` property names on Date fields. For example:

```json
[
  {"id": "onTime", "type": "Date", "displayName": "On Time",
   "prefix": "jcrContent", "namespace": "http://www.jcp.org/jcr/1.0",
   "propertyName": "onTime", "hideTime": "datetime", "showTimezone": true,
   "defaultTimezone": "UTC"}
]
```

The `jcrContent` prefix is a panel routing alias, not a new public XMP namespace. Only `onTime` and `offTime` have the supported content-node write path in 2.0.31; other content-level properties stay read-only. AEM scheduling/replication setup remains a server prerequisite. View JSON is not where Asset Link endpoints, login tokens, or credentials belong. See [AEM ownership](AEM-and-Adobe-Asset-Link).

## Informational, layout, and search fields

Map, FileHistory, Links, Fonts, SwatchGroups, and PlateNames use `id`, `type`, `displayName`, optional `customToolTip`, and `hideWhenEmpty`. Their data comes from standard metadata/host APIs; `readOnly: false` does not create an editing API. Map also accepts `mapHeight`; values below 100 or absent use 240 pixels. Image Regions interprets preview sizing separately.

Divider/Subsection use `id`, `type`, `displayName`, and optional `sectionLink`. Search uses `type: "Search"` through the configured search wrapper; interactive conditions and scan progress are not stored View field properties. These fields do not require ordinary XMP namespace/property definitions. Their availability varies by host; Lightroom shows its own layout headings but excludes the informational/search controls.
