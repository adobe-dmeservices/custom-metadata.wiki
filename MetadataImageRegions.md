# Image Regions

**Image Regions** shows regions associated with an image, with a preview and details for the selected region. The preview accounts for image orientation. Region names, boundaries, identifiers, content types, roles, and configured additional properties are represented using IPTC Image Regions.

Select a region to inspect its details and use the available edit controls to change its data. Review the preview and field values before saving. Edits remain pending until **Save Changes** in Bridge or **Commit Changes** in document hosts; also save the host document where required.

## IPTC and MWG origins

The panel identifies whether region data originated as IPTC Image Regions or MWG Regions. **Convert MWG Regions to IPTC Image Regions when saving** is enabled by default. Merely viewing an asset does not convert its metadata. Saving with conversion enabled removes the converted MWG entries; MWG-only properties are preserved inside the converted regions. Review the conversion notice and resulting regions before saving; turn the option off in the View Editor when conversion is not appropriate for your workflow.

## Configuration and limits

The View Editor creates the required IPTC property mappings and offers a Structure-like editor for additional region fields. Keep the required boundary, name, identifier, content-type, and role definitions intact. See [the specialized JSON reference](Advanced-Configuration-Specialized).

Coordinates describe the image, not a page selector or time-based video tracking system. Do not assume support for selecting arbitrary pages of a multipage document or tracking objects through a video timeline. This field is not supported in Lightroom Classic.

Preview and conversion screenshots are published and visually reviewed but not yet embedded here; see the [screenshot checklist](Documentation-Screenshot-Checklist).
