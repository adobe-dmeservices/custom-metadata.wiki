# Field types and compatibility

A **View** is a form, a **field** is a control in that form, and a **property** is the stored metadata it addresses. Choosing a field does not make its property writable. File format, application, permissions, and connection state also matter.

This guide describes the configuration available in [2.0.31](https://github.com/adobe-dmeservices/custom-metadata/releases/tag/2.0.31). It is not a certification of every field/file/application combination.

| Group | Fields and guidance |
|---|---|
| Text and links | [Text / MultiText](MetadataText), [Language Alternatives](Language-Alternative-Support) (`AltLangText`, `MultiAltLang`), [URL / MultiURL](MetadataURL) |
| Numbers and dates | [Number / MultiNumber](MetadataNumber), [Date / MultiDate](MetadataDate) |
| Choices | [Dropdown / MultiDropdown](MetadataDropdown), [Checkbox / CheckboxGroup](MetadataCheckboxes), [Switch / SwitchGroup](MetadataSwitch), [RadioGroup](MetadataRadioGroups), [Tags](MetadataTags), [HierarchicalTags](MetadataHierarchicalTags) |
| Compound and derived values | Structures, [Tables](MetadataTable), [Calculation](MetadataCalculation), [Hidden and synchronization](Hidden-Fields-and-Synchronization) |
| Specialized metadata | [Image Regions](MetadataImageRegions), [Quicktime Metadata](MetadataQuickTime), [Office Document Metadata](MetadataOffice), [Premiere Clip configuration](Advanced-Configuration-Compound), [AEM Tags](MetadataAEMTags), [AEM AI suggestions and Smart Tags](MetadataAEMAI) |
| Informational | [Map](MetadataMap), [File History](MetadataHistory), [Links](MetadataLinks), [Fonts](MetadataFonts), [Swatches and Plates](MetadataSwatches) |
| Layout and search | Divider, Subsection, [Search / Bridge Filter by metadata](MetadataSearch) |

Most ordinary editable fields address XMP. Quicktime fields address embedded properties in supported MP4/MOV files; Office fields address DOCX/XLSX/PPTX properties. AEM-linked assets use [AEM as their authoritative metadata source](AEM-and-Adobe-Asset-Link), not an independently editable local copy.

The CEP panel disables unsupported properties by default. For Office documents, only Office Document Metadata fields are enabled; ordinary XMP fields are not enabled. QuickTime files can expose ordinary XMP fields as well as embedded Quicktime fields, but that does not guarantee a write path in every host or file. Ordinary XMP files do not enable Quicktime or Office fields. [Hide unsupported properties](Preferences-and-Display) changes presentation, not support or permissions.

Informational fields depend on the host's document APIs and are not ordinary editable XMP controls. Layout fields do not store metadata. Search is a Bridge workflow. See the separate [Lightroom Classic support list](Custom-Metadata-Panel-in-Lightroom-Classic); shared View JSON does not mean identical controls or behavior.

For exact JSON type names and configuration keys, use [Advanced Configuration](Advanced-Configuration).
