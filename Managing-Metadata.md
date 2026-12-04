### **Managing Metadata**

Use the [Field Types and Compatibility](Field-Types-and-Compatibility) catalog for the complete field set. The descriptions below retain common workflows; they are not an exhaustive catalog. A View determines the form, not metadata writability.

1.	When you select a supported asset, the Custom Metadata Panel should populate with fields from the active View. These fields are configurable via the [View Editor](https://github.com/adobe-dmeservices/custom-metadata/wiki/Using-the-View-Editor).

	- ***Important Note:** While Bridge provides a set of predefined forms in the built-in Metadata Panel (seen on the right below), users can configure the Custom Metadata panel to consolidate metadata fields from several of the Bridge forms, or introduce completely new metadata schemas to Bridge. See the [View Editor](https://github.com/adobe-dmeservices/custom-metadata/wiki/Using-the-View-Editor) section for more details.*

![Managing Metadata](https://github.com/adobe-dmeservices/custom-metadata/raw/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/Managing%20Metadata.jpg)

2.	Users view, modify and enter new metadata via these fields. Based on the View settings, certain fields may be read only. Others may be required before a user can submit changes. Others may require data be present in another field in order for them to activate. There are many options, which are covered in the [View Editor](https://github.com/adobe-dmeservices/custom-metadata/wiki/Using-the-View-Editor) section below.

	The following form field types are supported:
	-	**Text (single- and multi- value)**
		-	Text fields allow users to enter freeform text.
		-	Multi-Text fields allow users to create a list of values, which can be stored as ordered or unordered lists. The default is unordered lists.
	-	**Date (single- and multi-value)**
		-	Date fields include a date and time picker. Users can enter date and time as freeform text as well. The form will attempt to conform the freeform text to a date formatted value. Users can use relative terms such as "yesterday" and "three weeks from now," as well as "2 days ago" and "45 min from now." If the field needs to adjust the formatting, it will highlight the value in a red border, alerting the user that it has made a formatting change. When the user submits the change, the form will include a warning indicator that it has changed the formatting. The next time you view the file, the formatting will be correct.
		-	Multi-Date fields allow users to enter multiple dates, which will be stored as an ordered list. You can also store values in an unordered list.
	-	**Dropdown (single- and multi-value)**
		-	Dropdown fields have a defined set of values. Users choose values from a dropdown menu. The form allows you to include friendly text as well as the specific value, so that users can more easily locate choices. Dropdown fields allow users to type in the field, which will reduce the choices to matching values. Users can navigate the dropdown with their arrow keys, and then hit **Enter** or **Return** when they arrive at their choice.
		-	Multi-Dropdown fields allow users to select one or more of the predefined values, which can be stored as ordered or unordered lists. The default is unordered lists.
	-	**Checkbox and Checkbox Groups**
		-	Checkbox fields have checked and unchecked states corresponding to two possible values. Additionally, Checkbox fields will show a dash (-) if there is no defined value, and will turn red if the set value is not one of the two defined values.
		-	Checkbox Groups allow users to choose one or more values from a set of predefined values. Checkboxes in Checkbox groups do not have an unchecked value. The values are stored in a list, which can be ordered or unordered. The default is unordered. Checkbox Groups can appear vertically or horizontally.
	-	**Switch and Switch Groups**
		-	Switch fields have checked and unchecked states corresponding to two possible values. Additionally, Switch fields will turn red if the set value is not one of the two defined values.
		-	Switch Groups allow users to choose one or more values from a set of predefined values. Switches in Switch groups do not have an unchecked value. The values are stored in a list, which can be ordered or unordered. The default is unordered. Switch Groups can appear vertically or horizontally.
	-	**Radio Groups**
		-	Radio Groups allow users to select one from many predefined values. Radio Groups can appear vertically or horizontally.
	-	**Constrained value fields (Tags)**
		-	Tags are similar to text fields, however their values are constrained to specific values. Users can type in the field and all matching predefined values will appear below the field, similar to a dropdown. Users can see all available tags by typing and deleting everything in the field. Users can apply multiple tags to a file.
	-	**AEM Tags**
		-	AEM Tags uses AEM's taxonomy. Admins can load the vocabulary from AEM or provide its JSON; users can browse and filter tags. For AEM-linked assets, [metadata saves go to AEM](AEM-and-Adobe-Asset-Link), not an independently rewritten local checkout.
	-	**Dividers and Subsection Dividers**
		-	Dividers offer a way to separate forms into sections. Dividers appear with a large font and rule below the text. Subsection Dividers are smaller and do not have a rule.
	-	**Map**
		-	The Map field displays an interactive map based on the GPS coordinates embedded in the file. Users can zoom and pan the map. See [Map](https://github.com/adobe-dmeservices/custom-metadata/wiki/MetadataMap) for details.
	-	**History**
		-	The History field shows the modification history recorded in the file's XMP metadata (`xmpMM:History`). Each entry shows the action, timestamp, and software that made the change. See [History](https://github.com/adobe-dmeservices/custom-metadata/wiki/MetadataHistory) for details.
	-	**Links**
		-	The Links field lists the files linked into the current document. Clicking a link navigates to that file in Bridge, or selects it in the host application. See [Links](https://github.com/adobe-dmeservices/custom-metadata/wiki/MetadataLinks) for details.
	-	**Fonts**
		-	The Fonts field lists the fonts used in the document, with their type (OpenType, TrueType, etc.) and a CSV export option. See [Fonts](https://github.com/adobe-dmeservices/custom-metadata/wiki/MetadataFonts) for details.
	-	**Swatches and Plates**
		-	The Swatches field displays the color swatches used in the document as color chips, with an option to export them as an Adobe Swatch Exchange (.ase) file. The Plates field displays the ink separations used for print production. See [Swatches and Plates](https://github.com/adobe-dmeservices/custom-metadata/wiki/MetadataSwatches) for details.
	-	**Search**
		-	The Search field (Bridge only) lets users search across files in the current folder by metadata value. Results are presented as a Bridge collection. See [Search](https://github.com/adobe-dmeservices/custom-metadata/wiki/MetadataSearch) for details.

3.	Edit the values in the form and review the green pending-change indicators. Click **Save Changes** in Bridge or **Commit Changes** in document hosts. Also save the host document to persist committed document metadata. **Revert** restores form values in the current selection/session; do not treat it as a guaranteed rollback of previously saved file or AEM metadata. See [Reverting Changes](Reverting-Changes).
	- ***Important Note:** If you deselect your file or select another file, the Custom Metadata panel will warn you and ask if you want to commit your changes before changing the selection.*

4.	To validate changes or to view the entire XMP metadata record for a file, you can right click on an image and choose **File Info…**. You can also select the file and choose **File>File Info…** or use the keyboard shortcut **cmd/ctrl - i**.

	![File Info](https://github.com/adobe-dmeservices/custom-metadata/raw/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/File%20Info.jpg)

### Saving and unavailable states

Wait while **Saving...** is shown. **File Locked** means the file cannot currently be written; **AEM Unavailable** means the authoritative AEM metadata source is unavailable. Do not assume autosave, local fallback, or that a View setting overrides either state. Lightroom uses its own save workflow, not these CEP button labels.

For newer workflows, see [Image Regions](MetadataImageRegions), [Quicktime Metadata](MetadataQuickTime), [Office Document Metadata](MetadataOffice), [Hierarchical Tags](MetadataHierarchicalTags), [AEM AI suggestions](MetadataAEMAI), [Calculation](MetadataCalculation), and [Hidden synchronization](Hidden-Fields-and-Synchronization).