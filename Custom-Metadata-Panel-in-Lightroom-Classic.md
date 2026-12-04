### Custom Metadata Panel in Lightroom Classic

Lightroom Classic uses a separate Custom Metadata plug-in and shares configuration with the CEP panel subject to its supported field set. Shared Views, Tabs, and Presets do not imply identical rendering or behavior.

With the plug-in installed, use **Library > Plug-in Extras > Edit Custom Metadata...**. **Panel Window Size...** adjusts the editor window separately from CEP font scaling.

**Installation caution:** the public [2.0.31 release](https://github.com/adobe-dmeservices/custom-metadata/releases/tag/2.0.31) lists a CEP ZXP. This is not proof that Lightroom's separate plug-in and native helper are automatically installed. A confirmed deployment recipe and current installation screenshots remain [pending](Documentation-Screenshot-Checklist); do not infer Lightroom minimum host versions from CEP compatibility or SDK manifest numbers.

> **Note:** You must edit Views and Tabs in Bridge or another supported application. Editing Views and Tabs is not available in Lightroom Classic.

---

#### Switching Between Tabs

Use the View selector provided by the plug-in. Open **File > Plug-in Manager...**, select **Custom Metadata**, and find **Custom Metadata for LrC**. **Active template:** shows the loaded View name and field count, or loading/error status; it does not display a remote URL. **Settings file:** identifies the shared configuration file. When multiple Views are configured, **Switch to: Choose Template...** opens a separate **Choose View Template** dialog listing View names. The button is absent with only one View. Add or edit shared Tabs/Views through the CEP panel, then restart Lightroom after configuration changes. See the [clarified capture request](Documentation-Screenshot-Checklist#clarified-lightroom-capture) for the corresponding illustration.

#### Remote Views and recovery in 2.0.31

Views configured with a URL are fetched in the background whenever loaded. They are not cached. Download, HTTP, and JSON errors are reported; the plug-in does not silently substitute another View.

For a broken definition, **Continue Without Broken Fields** loads only accepted fields without repairing the file. An invalid Structure/Table child skips the whole compound field. **Choose Another View** selects an alternative; **Cancel** returns to the previous View including unsaved values. Lightroom does not provide CEP's **Edit View** action. See [View recovery](Troubleshooting-Views).

#### Headings and Presets

In **Edit Custom Metadata...**, Dividers use a larger bold heading, Subsections use a standard bold heading, and Structure titles use a small bold uppercase heading. Applying [selective Presets](Metadata-Presets) populates the form for review before save.

---

#### Supported Field Types

The plug-in maps the following ordinary field families. Controls and advanced settings are not all equivalent to CEP:

| Field Type | Notes |
|---|---|
| Text / MultiText | ✓ |
| Language Alternative / MultiAltLang | ✓ |
| Number / MultiNumber | ✓ Partial support for EXIF rational format, decimal precision, and display unit (2.0.21) |
| Date / MultiDate | ✓ |
| Dropdown / MultiDropdown | ✓ |
| Checkbox / Checkbox Group | ✓ |
| Switch / Switch Group | ✓ |
| Radio Group | ✓ |
| Structures | ✓ |
| Tags | ✓ |
| URL / MultiURL | ✓ |
| Section Divider / Subsection Divider | ✓ |

---

#### Unsupported Field Types

The following field types are **not available** in Lightroom Classic. If a View contains these fields, they are silently hidden when the View is loaded — they do not cause errors and do not affect the other fields in the View.

| Field Type | Why it is not available |
|---|---|
| [Map](https://github.com/adobe-dmeservices/custom-metadata/wiki/MetadataMap) | Requires document-level APIs not available in Lightroom Classic |
| [History](https://github.com/adobe-dmeservices/custom-metadata/wiki/MetadataHistory) | Reads XMP history from the host application; not exposed in LrC |
| [Links](https://github.com/adobe-dmeservices/custom-metadata/wiki/MetadataLinks) | Requires the host application's linked-item document model |
| [Fonts](https://github.com/adobe-dmeservices/custom-metadata/wiki/MetadataFonts) | Requires the host application's font enumeration API |
| [Swatches / Plates](https://github.com/adobe-dmeservices/custom-metadata/wiki/MetadataSwatches) | Requires the host application's color swatch and ink model |
| [Search](https://github.com/adobe-dmeservices/custom-metadata/wiki/MetadataSearch) | Bridge-only; creates a Bridge collection from search results |
| Table | Not supported in LrC |
| Calculation | Calculated fields are not evaluated in LrC |
| Hidden | Hidden fields are not supported in LrC |
| Camera Metadata (QuickTime) | Requires atom-level file access not available in LrC |
| Office Metadata | Office document formats are not applicable in LrC |
| Image Regions | Interactive region UI is not provided; it is not an editable text fallback |
| Hierarchical Tags | Constrained tree browser is not provided |
| AEM Tags / AEM Smart Tags / AI Title / AI Description / AI Keywords | Requires AEM context; no equivalent plug-in fields |
| Premiere Clip | Premiere-specific metadata |

These types can coexist with supported fields in a shared View, but unsupported fields do not become editable in Lightroom. A View with no supported fields reports that condition. Malformed definitions can still trigger recovery; exclusion of a type is not blanket acceptance of invalid JSON.

---

#### Hierarchical Keywords

Lightroom Classic uses a hierarchical keyword system. When writing Tags fields that contain hierarchical keywords, the panel uses the `|` character as the hierarchy separator (e.g., `Animals|Birds|Heron`), matching Lightroom's own keyword sync behavior. This ensures that keywords written by the Custom Metadata Panel appear correctly in the Lightroom keyword hierarchy, and that keywords created in Lightroom appear correctly in the panel.

This ordinary Tags/keyword convention is distinct from the [Hierarchical Tags field](MetadataHierarchicalTags), which Lightroom does not render. See [Advanced Configuration](Advanced-Configuration) for shared JSON schemas and compatibility notes.
