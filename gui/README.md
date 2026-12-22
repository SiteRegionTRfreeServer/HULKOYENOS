# HULKOYENOS GUI

**Status: design phase.**

The project will have a custom graphical interface rather than presenting the upstream Nyx interface as the final HULKOYENOS UI.

## Initial screen map

1. **Home** — HULKOYENOS identity, build version, and verified platform status.
2. **Device** — only hardware properties that the active platform backend can verify.
3. **Storage** — read-only inventory initially; no formatting or write actions.
4. **Diagnostics** — logs, component status, and test results.
5. **Settings** — UI preferences and non-destructive configuration.

## UI principles

- Dark, high-contrast interface with restrained red accents.
- Clear focus indication and controller/touch navigation only when input support is verified.
- Every unavailable feature is visibly disabled and labelled.
- UI code calls abstract services; it does not access hardware registers directly.
- No destructive action is exposed in the initial prototype.

## Implementation decision

The rendering and input technology has not yet been selected. Do not introduce a dependency or claim compatibility with the bootloader environment until the upstream build system and target constraints have been audited.
