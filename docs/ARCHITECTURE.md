# HULKOYENOS architecture

## Scope

HULKOYENOS is an experimental Hekate-based bootloader research project targeting Nintendo Switch 2. This document describes intended boundaries; it does not assert that the target hardware is supported.

## Logical layers

### 1. Upstream-derived bootloader core

- Track the exact upstream Hekate revision used as the baseline.
- Keep upstream changes isolated and reviewable.
- Preserve file-level copyright and license notices.
- Do not infer Switch 2 compatibility from successful compilation for another device.

### 2. Platform interface

Platform-dependent operations must be behind explicit interfaces. A platform implementation is only enabled after its hardware assumptions and test evidence are documented.

Candidate interface areas (not yet implemented):
- platform identification;
- memory and display discovery;
- input discovery;
- storage enumeration;
- safe diagnostic logging.

No register addresses, memory maps, boot arguments, or security-state transitions are specified here because they have not been independently verified for Switch 2.

### 3. Custom GUI

The HULKOYENOS GUI is intended to be a separate presentation layer. It should consume capability/status data from the core rather than directly performing hardware operations.

Initial screens:
- Home / project status;
- Device information (verified fields only);
- Storage overview (read-only until proven safe);
- Logs and diagnostics;
- Settings.

Unavailable capabilities must be shown as unavailable, not as actionable menu items.

### 4. Configuration

Configuration parsing must:
- reject malformed or unknown critical values safely;
- use documented defaults;
- avoid enabling destructive actions implicitly;
- distinguish saved settings from detected hardware facts.

### 5. Host-side validation

Before device integration:
- compile independent GUI and utility components on the host;
- unit-test parsers and state transitions;
- run static analysis on modified C code;
- use mocks for platform services;
- keep test fixtures separate from device binaries.

## Development gates

1. **Source audit:** identify upstream baseline, source files, build scripts, and license notices.
2. **GUI prototype:** implement and test the interface without hardware access.
3. **Platform research:** document primary sources and verified observations.
4. **Read-only integration:** expose only validated identification and diagnostic operations.
5. **Boot-path research:** no implementation or release claim until the relevant Switch 2 boot interfaces are documented and testable.

## Non-goals

- Guessing Switch 2 boot-chain details from Switch 1.
- Circumventing security controls through undocumented or speculative procedures.
- Writing to NAND, fuses, boot partitions, or other persistent state as part of early development.
- Advertising an untested image as bootable.
