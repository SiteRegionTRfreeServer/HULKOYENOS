# Nintendo Switch 2 platform layer

**Status: research only — no verified boot implementation.**

This directory is reserved for Switch 2-specific research and, later, code backed by reproducible evidence.

## Current support matrix

| Area | Status |
| --- | --- |
| Device identification | Not implemented |
| SoC / memory map | Not independently verified here |
| Display and input | Not implemented |
| Storage interfaces | Not implemented |
| Boot-chain integration | Not implemented |
| Safe diagnostics | Not implemented |
| Physical-device boot test | None |

## Evidence requirements

Every platform-specific addition must include:
- hardware model and firmware/software revision;
- primary documentation or reproducible observation;
- exact scope of the test;
- expected and observed output;
- risk classification (read-only or state-modifying);
- limitations and known unknowns.

Do not copy Switch 1 Tegra X1 constants, register definitions, payload assumptions, or boot procedures into this directory unless an authoritative source establishes that they apply.

## Safety boundary

Early development is limited to documentation, host-side mocks, static analysis, and read-only research. No NAND, fuse, boot-partition, or persistent configuration writes are part of the current project scope.
