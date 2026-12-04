# Documentation screenshot checklist

**Latest incremental review: December 4, 2026, 21:05 UTC.** A fresh collection comparison found one replacement (AEM checkout controls) and five new PNGs (two AEM vocabulary steps, two publishing-date captures, Preferences). Only these changed/new files were downloaded with cache-busting and visually inspected; their bytes matched the live GitHub blob hashes. All 13 essential PNGs remain published. Unchanged rows retain the prior visual findings, not a new inspection claim. Three additional capture groups now have published images; 14 remain pending/held.

Maintain new captures alongside the public guide's existing image collection, `Images_CEP_ Adobe Bridge User Guide`. Keep these stable lowercase filenames. Use synthetic metadata and neutral paths/URLs; exclude personal paths, credentials, customer material, and misleading composite states. Alt text should describe the task. Capture optional companions only when necessary for readability.

## Essential captures

Every page link below is an **intended destination, not an existing image reference**. Existing older illustrations do not establish that the new assets are referenced.

| Filename | Intended Markdown destination(s); not yet embedded | Composition to check | Status |
|---|---|---|---|
| `custom-metadata-panel-overview.png` | [User guide](Custom-Metadata-Panel-user-guide), [Managing Metadata](Managing-Metadata) | Bridge tabs, fields, sections, filter and action bar | [Fresh replacement inspected][overview]; personal breadcrumb/Favorites details now blurred. Prior path caveat resolved; suitable, with a full-size link for small UI text. |
| `view-editor-field-types.png` | [View Editor](Using-the-View-Editor), [Field catalog](Field-Types-and-Compatibility) | Readable current field picker | [Retrieved/inspected][types]; choices readable. Overlapping menu crops form a composite, not one simultaneously open picker; caption accordingly. |
| `image-regions-preview.png` | [Image Regions](MetadataImageRegions) | Oriented preview and selected-region details | [Retrieved/inspected][regions]; suitable: upright preview, four region boxes and selected-region controls. Annotation describes orientation; pixels alone do not prove the underlying tag. |
| `image-regions-mwg-conversion.png` | [Image Regions](MetadataImageRegions) | MWG origin and conversion notice | [Retrieved/inspected][mwg]; suitable: MWG labels and save-conversion notice readable. Does not show the editor conversion toggle; no separate setting capture required for this illustration. |
| `quicktime-embedded-properties.png` | [Quicktime Metadata](MetadataQuickTime) | Embedded values; configuration choices/sync would need a separate capture | [New PNG retrieved/inspected][quicktime]; readable populated rating, Manufacturer and Director fields with Save Changes. No personal filesystem path visible, but portrait/name remain. Does not show Embedded Property picker or Sync with XMP; caption as populated Quicktime fields, not configuration UI. |
| `office-custom-property-types.png` | [Office Metadata](MetadataOffice) | Custom Property and Data Type menu | [Retrieved/inspected][office]; five types readable. Composite includes property-menu crops and a blank custom name; caption as a menu overview, not a completed example or simultaneous live menus. |
| `aem-asset-link-controls.png` | [AEM and Asset Link](AEM-and-Adobe-Asset-Link) | InDesign AEM checkout controls | [Replacement retrieved/inspected][assetlink]; overlay now says "Check assets out" and workspace name is blurred, resolving prior wording/privacy issues. Suitable for checkout/Cancel Checkout context; metadata refresh/properties controls are still absent. |
| `aem-ai-promote-values.png` | [AEM AI](MetadataAEMAI) | Suggestions and promotion destinations | [Retrieved/inspected][ai]; suitable for keyword/Smart Tag merge controls only. Does not show Title/Description replacement or prove staged changes (Commit disabled). Caption narrowly; do not require a multi-state composite. |
| `presets-property-selection.png` | [Presets](Metadata-Presets) | Checked/unchecked preset properties | [Retrieved/inspected][presets]; suitable and readable: selected Image Regions, unchecked properties, Save Changes. |
| `lightroom-remote-view-manager.png` | [Lightroom Classic](Custom-Metadata-Panel-in-Lightroom-Classic), [Tab Manager](Using-the-Tab-Manager) | Plug-in Manager active template/status; see below | [New manager PNG retrieved/inspected][manager]; correct window, Custom Metadata selected, active View/count and Choose Template readable; paths blurred. Suitable for choosing Views. Active "LR Dividers" does not prove a remote URL; visible version is `2.0.22.2.0.22`, not release-2.0.31 evidence. |
| `lightroom-section-headings.png` | [Lightroom Classic](Custom-Metadata-Panel-in-Lightroom-Classic) | Divider, Subsection and Structure headings | [Fresh tighter crop inspected][headings]; all three heading styles remain readable. Suitable; Save and surrounding window are unnecessary for this task. |
| `view-recovery-dialog-cep.png` | [View recovery](Troubleshooting-Views) | Cause and CEP recovery actions | [Retrieved/inspected][cep]; suitable: JSON error, skipped Structure, Edit View, Choose Another View and Continue readable. |
| `view-recovery-dialog-lightroom.png` | [View recovery](Troubleshooting-Views), [Lightroom Classic](Custom-Metadata-Panel-in-Lightroom-Classic) | Lightroom recovery with Cancel | [Retrieved/inspected][lr]; suitable: public demo URL/error and three recovery actions including Cancel readable. |

These are publication/visual findings, not new host-behavior tests. None of the essential filenames or alternate assets is embedded in the current wiki pages; existing image references/alt text therefore remain outstanding, not implicitly approved. Keep destination links until the selected assets and captions are integrated. Suggested alt text should state only what is shown, for example "Preset editor with Image Regions selected and Description unchecked" or "Office property and data type menu overview (composite)." Do not imply that a composite depicts simultaneous controls.

The alternates are unchanged by blob comparison and were not downloaded again in this incremental review. [Quicktime.gif][quicktime-gif] remains supplemental: the previous review decoded and inspected frames 127, 170 and 255 of 298, showing rating/save and populated metadata, not picker/sync controls. This remains **partial animation inspection**, not whole-animation validation; the sampled frames expose a personal path. [RemoteViewInLR.png][remote] remains an editor screenshot with personal identity/photo, not the manager. Neither alternate is required now that the exact PNGs exist.

### Clarified Lightroom capture

The [published manager capture][manager] now demonstrates the intended window. To reproduce it, open **Lightroom Classic > File > Plug-in Manager...**, select the installed **Custom Metadata** plug-in, and expand **Custom Metadata for LrC** if necessary. **Active template:** shows the configured View **name and field count**, or loading/error status, **not the remote URL**. A confirmed remote demo URL can be stated in the caption, but is not established by this screenshot.

With more than one configured View, the same section also shows **Switch to: Choose Template...**. Include that button when present; it is correctly absent for a single View. The available View names appear in a **separate Choose View Template dialog**, opened by that button. An optional second capture of its expanded selector can illustrate the choices; do not demand both dialogs' controls in one composite. The chooser lists View names, not URLs.

The **Settings file:** row is not necessary to demonstrate View selection; the published image blurs the path. This is **not** the **Edit Custom Metadata...** editing window or CEP **Tab Manager**. Source and the published pixels agree on the layout; no live Lightroom session was exercised here. Suggested alt text: "Lightroom Plug-in Manager showing the loaded Custom Metadata View and Choose Template button." Treat the older visible plug-in version as an illustration of controls, not proof of the installed 2.0.31 version.

## Additional and replacement captures

All links are **intended destinations, not existing references to these filenames**.

The AEM vocabulary request is fulfilled by two separate, sequential captures with `-1`/`-2` filenames, not by the originally planned unsuffixed filename. No new composite is required. Published date captures cover the fields/mappings but not the requested timezone display.

| Filename | Intended Markdown destination(s); not yet embedded | Composition / prerequisite | Status |
|---|---|---|---|
| `hierarchical-tags-browser.png` | [Hierarchical Tags](MetadataHierarchicalTags) | Expanded vocabulary and selection; optional hierarchy-setting crop | Pending |
| `dropdown-linked-properties.png` | [Dropdown](MetadataDropdown), [Choice JSON](Advanced-Configuration-Choices) | Option/property columns and enabling setting; optional resultant values | Pending |
| `view-editor-spreadsheet-paste.png` | [View Editor](Using-the-View-Editor) | Multi-cell paste with starting cell identifiable | Pending |
| `date-timezone-options.png` | [Date](MetadataDate) | Three timezone configuration controls | Pending |
| `date-timezone-entry.png` | [Date](MetadataDate) | Specific timestamp and non-system entry timezone selector | Pending |
| `language-alternative-merge.png` | [Language alternatives](Language-Alternative-Support), [Conflicting values](Managing-Conflicting-Metadata-Values) | Multiple demo assets/languages, Merge All and pending output | Pending |
| `aem-tag-vocabulary-loader.png` (planned name) | [AEM Tags](MetadataAEMTags) | Load from AEM and namespace selection | Published and visually suitable as [aem-tag-vocabulary-loader-1.png][vocabulary1] / [aem-tag-vocabulary-loader-2.png][vocabulary2]: Load from AEM button, then checked namespaces and Load Selected. Instance URL blurred; both steps readable. Unsuffixed filename absent; use actual links. |
| `aem-publishing-dates.png` | [AEM and Asset Link](AEM-and-Adobe-Asset-Link), [Specialized JSON](Advanced-Configuration-Specialized) | On/Off Time and timezone | [Field capture inspected][publishing]: On Time, Off Time, Expiration readable; no timezone control shown (remaining composition gap). [aem-publishing-dates-in-view-editor.png][publishing-editor] adds readable mappings with path blurred. Annotation "automatically sync" must be qualified as saving changes to AEM, not autosave/server scheduling proof; Expiration is separate `prism:expirationDate`, not a third `jcrContent` mapping. |
| `preferences-display-options.png` | [Preferences](Preferences-and-Display) | Current Preferences; optional disabled/hidden same-View comparison | [Retrieved/inspected][preferences]; suitable, readable crop of all three requested preference labels. System contextual menus checked; What's New and Hide unsupported unchecked. Optional disabled/hidden comparison still pending. |
| `save-commit-status.png` | [Saving changes](Save-and-Discard-Pending-Changes), [Managing Metadata](Managing-Metadata), [Pinned controls](Save-and-Revert-Buttons-are-Pinned) | Labelled Bridge Save Changes/document Commit Changes/Saving... crops, not one host | Pending |
| `metadata-readonly-status.png` | [Managing Metadata](Managing-Metadata), [AEM and Asset Link](AEM-and-Adobe-Asset-Link) | Labelled File Locked and AEM Unavailable states | Pending |
| `bridge-filter-by-metadata.png` | [Search](MetadataSearch) | Integrated entry, conditions, origin labels and collection result | Pending |
| `view-editor-template-path.png` | [View Editor](Using-the-View-Editor) | Clickable neutral local path or public JSON URL | Pending |
| `calculation-field-editor.png` | [Calculation](MetadataCalculation) | Mode, references and formula; optional result companion | Pending |
| `hidden-field-sync-targets.png` | [Hidden and synchronization](Hidden-Fields-and-Synchronization) | Source sync selector with Hidden target | Pending |
| `lightroom-plugin-installation.png` | [Lightroom Classic](Custom-Metadata-Panel-in-Lightroom-Classic) | Confirm supported install method and native-helper package first | Hold |
| `marketplace-installation-current.png` | [Installation](Adding-the-Custom-Metadata-Panel-to-your-Application) | Confirm actual current marketplace flow first | Hold |

Optional companions `view-editor-field-types-specialized.png` ([View Editor](Using-the-View-Editor)) and `unsupported-properties-disabled.png` / `unsupported-properties-hidden.png` ([Preferences](Preferences-and-Display)) are also pending, not existing image references.

## Publication cautions

Confirm Lightroom plug-in/native-helper deployment separately; a CEP ZXP is not proof of automatic Lightroom installation. Verify Office date/read-only behavior and relevant host/file combinations on copies. The linked essential/alternate assets below were retrieved; unrelated external images and installation links were not revalidated. Address the row-specific caveats before embedding and use task-specific alt text. No user images were edited, replaced or deleted.

[overview]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/custom-metadata-panel-overview.png
[types]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/view-editor-field-types.png
[regions]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/image-regions-preview.png
[mwg]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/image-regions-mwg-conversion.png
[quicktime]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/quicktime-embedded-properties.png
[quicktime-gif]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/Quicktime.gif
[office]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/office-custom-property-types.png
[assetlink]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/aem-asset-link-controls.png
[ai]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/aem-ai-promote-values.png
[presets]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/presets-property-selection.png
[remote]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/RemoteViewInLR.png
[manager]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/lightroom-remote-view-manager.png
[headings]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/lightroom-section-headings.png
[cep]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/view-recovery-dialog-cep.png
[lr]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/view-recovery-dialog-lightroom.png
[vocabulary1]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/aem-tag-vocabulary-loader-1.png
[vocabulary2]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/aem-tag-vocabulary-loader-2.png
[publishing]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/aem-publishing-dates.png
[publishing-editor]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/aem-publishing-dates-in-view-editor.png
[preferences]: https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/preferences-display-options.png
