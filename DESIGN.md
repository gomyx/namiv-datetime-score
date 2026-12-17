# namiv-datetime-score design notes

These design notes explain why namiv-datetime-score keeps its datetime score report sorted, small and free of runtime dependencies.

Covers datetime score for TOML files. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A table cannot be defined twice, even with the same keys, so this case is handled explicitly.
