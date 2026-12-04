# AEM and Adobe Asset Link

For assets recognized through Adobe Asset Link, AEM is the authoritative metadata source. Metadata saves go to AEM even when an asset is checked out. Saving metadata does **not** automatically rewrite the local checkout's embedded metadata.

Use **Fetch asset Metadata from AEM** to refresh values, and **Open asset properties in AEM** to inspect the asset in your browser. Refreshing is not saving; review pending edits before refreshing. Checkout and **Cancel Checkout** are separate asset operations with their own confirmation, not substitutes for saving metadata.

An unavailable AEM source makes metadata read-only rather than silently switching to local XMP. Check the Asset Link connection, asset context, access permissions, and server availability when the panel shows **AEM Unavailable**. A View cannot override unavailable-source or server permission restrictions.

## Scheduled availability

Appropriately configured Date fields can address **On Time** and **Off Time**, using the `jcrContent` mapping described in [specialized configuration](Advanced-Configuration-Specialized). These are scheduled asset availability properties, not arbitrary writable content-node properties. Other content-level properties without a supported write path stay read-only.

Writing a date alone does not guarantee publication or unpublication: the AEM server's scheduling/replication setup and the user's permissions must support the workflow. Confirm the schedule and timezone in AEM with your administrator. This guide does not prescribe a server deployment configuration.

See [AEM Tags](MetadataAEMTags) for taxonomy selection and [AEM AI suggestions](MetadataAEMAI) for promotion into editable metadata. AEM fields are not supported in Lightroom Classic.
