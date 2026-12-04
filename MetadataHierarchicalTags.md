# Hierarchical Tags

**Hierarchical Tags** provides typeahead and a tree browser for a constrained vocabulary. Both branches and leaves can be selected. Labels guide the user; node values are the stored identifiers.

By default, a selection stores the node's own value, not its ancestor labels or path. Enable **Record hierarchy in value** when ancestor values are needed to disambiguate repeated values. **Top-level separator** joins the first two path segments; **Hierarchy separator** joins later segments. The editor offers pipe, slash, backslash, and colon. For `dc:subject`, pipe separators are enforced to preserve the Bridge/Lightroom keyword convention.

Use unique stable values when hierarchy recording is off. See [the vocabulary JSON schema and example](Advanced-Configuration-Choices).

This is distinct from [AEM Tags](MetadataAEMTags) and Lightroom Classic's keyword hierarchy. Lightroom Classic does not render the Hierarchical Tags field, although its ordinary Tags workflow supports hierarchical keywords.
