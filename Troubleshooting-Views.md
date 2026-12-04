# Recovering and repairing Views

In 2.0.31, a View load error identifies the problem, field, and JSON location. Use the recovery choice that fits your intent:

| Choice | Result |
|---|---|
| Continue Without Broken Fields | Opens only accepted fields; does not repair or save the View file |
| Choose Another View | Selects another configured View |
| Edit View (CEP hosts) | Opens the View Editor for repair, including malformed JSON |
| Cancel (Lightroom Classic) | Restores the previous View, including unsaved values |

CEP recovery has **Back** rather than Lightroom's Cancel behavior. If a child field is invalid, the entire Structure or Table is skipped to avoid partial metadata writes. Skipped fields are not read or written. Bridge Filter includes only accepted fields after you choose to continue.

The View Editor adds missing IDs automatically and lists the repaired fields. **Save the View** to retain repairs; opening it is not enough. Duplicate IDs, invalid property definitions, and malformed JSON still need attention. Compare customized bundled Views with the updated 2.0.31 examples rather than replacing your customizations blindly.

For remote Views, verify the URL points directly to accessible JSON, the HTTP request succeeds, and the JSON has the required array shape. Lightroom downloads on each load with no cached copy and reports errors instead of silently substituting a different View.

See [Advanced Configuration](Advanced-Configuration) for schemas and [installation troubleshooting](Troubleshooting-Common-Installation-Issues) for missing-extension problems.
