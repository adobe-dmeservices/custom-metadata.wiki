# Hidden fields and synchronization

A **Hidden** field addresses a property without displaying an input control. It is useful as a destination for **Sync to another field**. The destination adopts the source value's shape, including arrays; Hidden does not imply scalar text storage.

Define the destination first, then select it from the source field's synchronization options. A source can have multiple targets. The editor allows compatible same-type targets or Hidden targets, excluding the source itself. Language-alternative sources also require compatible language settings. It prevents conflicting cross-links and restricts synchronization within Structures and fields already serving as targets.

This is not an arbitrary rules engine. Do not hand-author cycles or unsupported cross-Structure links to bypass editor restrictions. Synchronization is separate from [Quicktime Sync with XMP](MetadataQuickTime) and [Dropdown linked-property values](MetadataDropdown).

See [the exact `syncToFile` and Premiere `linkToFile` schemas](Advanced-Configuration-Compound). Hidden fields are not supported in Lightroom Classic. The JSON flag `hidden` is also distinct from the `Hidden` field type: it suppresses rendering but does not define a synchronization target.
