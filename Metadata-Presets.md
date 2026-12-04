### **Metadata Presets**
The Custom Metadata panel includes the ability to store a file's metadata as a **Metadata Preset**, which can be applied to other files. This is a handy tool if you have specific values you need to apply to a large set of assets. This capability is similar to Bridge's built-in Metadata Templates, which are found in the Tools menu. A key difference is that the Presets in the Custom Metadata Panel can include metadata that Bridge's Templates cannot display, as those are limited to the Schemas that Bridge supports.

When you create a Metadata Preset, choose the properties to include in the Preset editor. You can keep a stored value but uncheck its application; unchecked properties leave destination values unchanged. Only applicable properties in the current View are applied. Older Presets apply all of their contained applicable properties until edited into the current selective format.

The Presets menu appears at the bottom of the Custom Metadata Panel. Metadata Presets can be created in one View and then re-used in other Views. Custom Metadata will only apply values that appear in both Views. For instance, if you had Description, Keywords and Author City in one Preset and you applied it in a View with Description, Adoption Date and Alt Text defined, only the value for Description would be affected by the Preset.

The Preset Menu items may have a warning symbol. If so, the View has none of the Preset's properties, so applying the Preset would have no effect.

1. To create a Metadata Preset, select an asset, type a new name at the bottom of the panel, and click **+**. Review the property choices, check what should be applied, and click **Save Preset**. Names must be unique; use the edit action for an existing Preset. The screenshot below shows the older creation interface; a current property-selection capture is [pending](Documentation-Screenshot-Checklist).\
![New Metadata Preset](https://github.com/adobe-dmeservices/custom-metadata/raw/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/New_Metadata_Preset.png)

2. To apply a Metadata Preset, select one or more assets, choose a Preset, and use **Apply this preset**. Changed fields turn green. Included values can replace existing metadata, so review them before **Save Changes** (Bridge) or **Commit Changes** (document hosts), then save the host document where required. Choosing the Preset name alone is not the apply action.\
![Apply a Metadata Preset](https://github.com/adobe-dmeservices/custom-metadata/raw/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/Apply_a_preset.png)

3. To modify a Preset, choose it and click **Edit this Preset** (pencil). Review stored values and inclusion checkboxes; add available properties from the current asset with **+**, or remove properties with the trash can. Click **Save Changes** in the Preset dialog. You no longer need to delete and recreate a Preset simply to edit it.

Legacy field-ID Presets may need the original View to convert their properties. The editor reports unresolved legacy properties rather than saving an incomplete migration.

In Lightroom Classic, applying a Preset stages values in the form for review before save. It remains subject to Lightroom's supported fields. See [the separate Preset JSON reference](Advanced-Configuration-Tabs-and-Presets) for version 3, `apply`, and older value formats.

### **Importing and exporting Presets**
Users can export Presets to share with other users. This is helpful when a group of people need to use the same template when working with assets.

To export a Preset, open the Preferences pane and then click on **^ Export Preset...**. Select a preset from the menu, then choose a location to save it. Presets are JSON files. While you can edit them in an external editor, take care not to change the structure of the data in the file.\
![Export Preset](https://github.com/adobe-dmeservices/custom-metadata/raw/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/preset_export.png)

To import a Preset, open the Preferences pane and then click on **Import Preset...**. Browse to a Preset JSON file and select it.\
![Import Preset](https://github.com/adobe-dmeservices/custom-metadata/raw/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/preset_import.png)

If the Preset exists (by name), then you can choose to replace the existing Preset with the new one, or merge the two Presets. If you choose Merge, then any properties that exist in the imported Preset will replace properties in the existing Preset, but any properties that are unique to the existing Preset will remain after the import.