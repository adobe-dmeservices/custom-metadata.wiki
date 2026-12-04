# AEM AI suggestions and Smart Tags

These fields display **existing** AEM suggestions; they do not generate new AI content. They require an AEM-linked asset and an available AEM source.

| Field | Promotion destination | Behavior |
|---|---|---|
| AI Title (`AITitle`) | `dc:title` | Replaces destination text |
| AI Description (`AIDescription`) | `dc:description` | Replaces destination text |
| AI Keywords (`AIKeywords`) | `dc:subject` | Merges into Keywords |
| AEM Smart Tags (`AEMSmartTags`) | `dc:subject` | Merges into Keywords |

Include the destination property as an editable field in the same View. If it is absent, the disabled promotion action explains the missing target. Inspect suggestions and the current destination before promoting; replacements can remove existing text. Promotion stages changes for review and save rather than immediately publishing them.

These fields have fixed source/destination mappings; changing a display name does not redirect promotion. See [AEM ownership and saving](AEM-and-Adobe-Asset-Link) and [JSON configuration](Advanced-Configuration-Specialized). They are not supported in Lightroom Classic.
