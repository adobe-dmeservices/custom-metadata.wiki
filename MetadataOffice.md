# Office Document Metadata

**Office Document Metadata** (`OfficeMetadata` in JSON) addresses supported DOCX, XLSX, and PPTX document properties. It does not provide support for legacy DOC/XLS/PPT files or Lightroom Classic. Ordinary XMP fields are disabled for Office selections.

| Category | Office Property choices |
|---|---|
| Core | Title, Subject, Creator/Author, Description, Keywords, Category, Last Modified By, Revision Number, Created Date, Modified Date |
| App | Company, Manager, Application |
| Custom | Custom Property... |

For **Custom Property...**, enter a **Custom Property Name**, then choose **Data Type**:

| Label | JSON type identifier |
|---|---|
| Text (default) | `string` |
| Number (Integer) | `integer` |
| Number (Decimal) | `float` |
| Date | `date` |
| Yes/No | `boolean` |

For example, a fictional `ReviewApproved` custom property can use Yes/No. The View's `officeProperty` is `custom_ReviewApproved`; the actual Office custom property name is `ReviewApproved`, without that routing prefix. See [exact JSON keys and examples](Advanced-Configuration-Specialized).

## Date and read-only cautions

The Office date control displays a calendar date, not a general-purpose timestamp editor. In 2.0.31, an edited date is submitted with `T10:00:00Z` appended. Do not use it for workflows requiring preservation of the original time or apply the [ordinary XMP Date timezone controls](MetadataDate) to it.

Created Date, Modified Date, and Application are described as read-only in field help. UI protection also depends on the View's `readOnly` setting and incoming field state; this guide does not promise that these properties are always automatically protected. Set `readOnly: true` for properties that users must not change, and verify behavior on copies in the intended Office format and host. Office applications may maintain these properties themselves.

Current screenshots and a host/file behavior confirmation remain [pending](Documentation-Screenshot-Checklist).
