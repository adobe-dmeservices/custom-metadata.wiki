# Calculation fields

**Calculation** (`Calc` in JSON) derives a read-only result from other properties. Choose **String** to combine text or **Math** to evaluate an expression. In Math mode, choose **Radians** or **Degrees** for angular functions.

Use the editor's field picker to insert references. It displays friendly field names but stores references such as `{dc:description}` or `{QT:urat}`, not field IDs or display names. Referenced XMP properties must be present in the View. A missing input produces a missing-values message; do not treat the result as a reliable default.

For example, String mode can use `Summary: {dc:description}`. If a Number field named Quantity addresses `demo:Quantity`, Math mode can use `{demo:Quantity} * 2`. Put the result in a different writable destination property. A changed result is pending metadata and still needs saving.

The editor offers arithmetic and scientific controls, including powers, factorial, logarithms, roots, trigonometric functions, combinations/permutations, summation, and constants. Use the editor to compose these; do not assume arbitrary programming-language expressions are supported. In 2.0.31, a reference-free Math expression should not be relied on as an evaluated constant: the evaluation path is tied to field references.

See [the formula JSON example and limitations](Advanced-Configuration-Compound). Calculation is not supported in Lightroom Classic.
