# qigif-doc-sort-tool design notes

These design notes explain why qigif-doc-sort-tool keeps its doc sort report sorted, small and free of runtime dependencies.

Covers doc sort for YAML documents. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A document can hold several streams separated by ---, so this case is handled explicitly.
