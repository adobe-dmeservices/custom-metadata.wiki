# Quicktime Metadata

Choose **Quicktime Metadata** in the View Editor for supported MP4/MOV embedded properties. This is `CameraMetadata` in View JSON. Use **Embedded Property**, not an ordinary XMP namespace/property selector.

| Embedded Property | JSON `quickTimeAtom` | Sync with XMP destination |
|---|---|---|
| Image Rating | `urat` | `xmp:Rating` |
| Manufacturer | `manu` | `tiff:Make` |
| Camera Model | `modl` | `tiff:Model` |
| File Name | `\u00a9nam` | `dc:title` |
| Comment | `\u00a9cmt` | `exif:UserComment` |
| Description | `\u00a9des` | `dc:description` |
| Copyright | `\u00a9cpy` | `dc:rights` |
| Artist | `\u00a9art` | `dc:creator` |
| Keywords | `keyw` | `dc:subject` |
| Director | `\u00a9dir` | `video:Director` |
| Producer | `\u00a9prd` | `video:Producer` |
| Writer | `\u00a9wrt` | `dc:creator` |
| Encoding Tool | `\u00a9too` | `xmp:CreatorTool` |
| Album | `\u00a9alb` | `xmpDM:album` |
| Genre | `\u00a9gen` | `xmpDM:genre` |
| Year | `\u00a9day` | `photoshop:DateCreated` |

The escaped JSON strings above encode the copyright character used in the actual atom name. **File Name** is the embedded name/title property; editing it is not a filesystem rename.

Image Rating uses an embedded 0-100 scale by default. **Display as stars** offers a configurable display scale (defaults: minimum 0, maximum 100, five stars). **Sync with XMP** converts rating to 0-5 by rounding the embedded value divided by 20 and constraining the result to that range; it does not use the custom star-display range for this conversion.

**Sync with XMP** writes the property-specific destination on save. Title, description, comment, and copyright use language-alternative storage; creator and keyword destinations are lists. Keyword text is split on commas/semicolons. **Sync to another field** instead targets a compatible field in the same View and is configured separately. Neither setting makes unsupported files writable.

Review pending edits before saving. Embedded metadata availability depends on the actual file and host; work on a copy when changing video metadata. This field is not supported in Lightroom Classic. See [specialized configuration](Advanced-Configuration-Specialized) and [pending captures](Documentation-Screenshot-Checklist).
