# HULKOYENOS

**An experimental Hekate-based bootloader research project for Nintendo Switch 2 jailbreaked by HUKOYEN.**

HULKOYENOS aims to develop a Switch 2-focused bootloader with a custom graphical interface, a clearly separated platform layer, and carefully documented hardware capabilities.

> [!WARNING]
> **HUKOYEN is not tested for now — not a usable Switch 2 kernel exploit for jailbreak for now.** **TESTING FOR HUKOYEN IS IN PROGRESS, FOR NOW WAIT FOR OFFICIAL RELEASE IN THE REPOSITORY**

> [!WARNING]
> **Experimental project — not a usable Switch 2 bootloader.** Nintendo Switch 2 compatibility has not been established. No release binary is provided or implied to boot on retail hardware. Do not flash experimental images, modify boot partitions, or use undocumented boot-chain procedures.

## Project status

| Component | Status |
| --- | --- |
| Hekate source lineage and license review | Initial review |
| HULKOYENOS project documentation | In progress |
| Custom GUI design and implementation | Planned |
| Platform abstraction layer | Planned |
| Nintendo Switch 2 hardware support | Unverified / not implemented |
| Boot on physical Switch 2 hardware | Not supported or claimed |
| Release builds | None |

The repository currently contains Hekate-derived source/documentation. The presence of upstream code does **not** mean that it supports Nintendo Switch 2. Switch 2-specific functionality must be implemented and validated independently.

## Goals

- Maintain a traceable Hekate-based code lineage.
- Build a custom HULKOYENOS graphical interface, separate from the upstream Nyx presentation layer where technically feasible.
- Keep platform-specific code isolated from reusable bootloader components.
- Add hardware discovery and diagnostics only when their interfaces and results are verified.
- Document the boot flow, supported hardware, test evidence, and limitations before claiming compatibility.
- Prefer read-only development and test workflows until a safe, documented hardware path exists.

## Planned architecture

```text
HULKOYENOS/
├── bootloader/       # Hekate-derived bootloader code; changes must retain notices
├── gui/              # Custom HULKOYENOS user interface
├── platform/
│   └── switch2/      # Switch 2 research and verified platform-specific code
├── docs/             # Architecture, compatibility and development notes
├── tools/            # Host-side development and validation tools
├── LICENSE
└── README.md
```

This is a target organization, not a claim that every directory or subsystem is already implemented.

## Development principles

1. **Evidence before compatibility claims.** Distinguish documented facts, hypotheses, and tested behavior.
2. **No fabricated hardware interfaces.** Do not assume Switch 1 Tegra X1 registers, memory maps, payload formats, or boot procedures apply to Switch 2.
3. **Preserve upstream notices.** Retain copyright, license, and attribution notices in Hekate-derived files.
4. **No destructive experiments.** Initial work should use host-side tests, static analysis, mocks, and read-only diagnostics.
5. **Keep the GUI decoupled.** The interface must not pretend that unsupported boot, storage, or hardware operations are available.

## Building

There is currently no supported HULKOYENOS Switch 2 build target. Do not treat an upstream Hekate build as a HULKOYENOS Switch 2 image.

Build instructions will be added after the project has a verified host toolchain and a defined, testable target. Any host-side GUI prototype will have its own instructions.

## Compatibility

- **Nintendo Switch 2:** project target; compatibility is not implemented or verified.
- **Nintendo Switch (2017 / OLED / Lite):** not a declared target. Upstream Hekate capabilities do not automatically become HULKOYENOS features.

## Upstream project and licensing

HULKOYENOS is based on work from **Hekate** by its original contributors, including naehrwert, st4rk, and CTCaer.

- Upstream project: [CTCaer/hekate](https://github.com/CTCaer/hekate)
- License: [GNU General Public License v2.0](./LICENSE)

Hekate-derived portions remain subject to their applicable GPL-2.0 terms and original copyright notices. Changes to derived files must be marked as required by the license. Independent contributions must not remove or overwrite upstream attribution.

Nintendo Switch is a trademark of Nintendo. HULKOYENOS is an independent community project and is not affiliated with, endorsed by, or sponsored by Nintendo.

## Contributing

Contributions are welcome. Before proposing hardware-specific code, include:

- the exact hardware and software revision tested;
- the source for any register, protocol, or boot-chain claim;
- a reproducible test procedure;
- the expected result and the observed result;
- a clear statement of whether the operation is read-only or modifies persistent device state.

Do not submit undocumented offsets, guessed addresses, unverified payloads, or instructions that could put a device at risk.

## Roadmap

- [x] Establish project identity and initial compatibility disclaimer.
- [x] Document Hekate lineage and GPL-2.0 obligations.
- [ ] Audit the imported source tree and record the exact upstream baseline.
- [ ] Define GUI design system and host-side prototype.
- [ ] Define platform abstraction interfaces without assuming Switch 1 hardware compatibility.
- [ ] Add host-side unit tests and static checks.
- [ ] Publish a compatibility report backed by reproducible evidence.

## Disclaimer

This project is provided for research and development. It is not a recovery tool, exploit, jailbreak, or supported boot solution. Use of experimental boot software can permanently damage a device or cause data loss. No warranty is provided; see the [GPL-2.0 license](./LICENSE).
