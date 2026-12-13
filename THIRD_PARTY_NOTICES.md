# Third-party notices

Arcyn Monitor includes or uses:

| Component | Use | License |
|---|---|---|
| PawnIO modules `AMDFamily17.bin`, `IntelMSR.bin`, `SmbusPIIX4.bin` (namazso/PawnIO.Modules 0.2.12) | Read CPU core and DDR5 temperatures on Windows, embedded in the exe | LGPL-2.1, see `licenses/PawnIO-Modules-LGPL-2.1.txt`. Source: https://github.com/namazso/PawnIO.Modules |
| PawnIO driver (namazso/PawnIO.Setup) | Optional. **Not bundled.** The Windows installer downloads the official setup from GitHub and checks its SHA-256 | See https://github.com/namazso/PawnIO.Setup |
| Rajdhani font (Indian Type Foundry) | UI font, embedded | SIL Open Font License 1.1, see `licenses/Rajdhani-OFL.txt` |
| Rust crates (egui/eframe, sysinfo, wgpu, nvml-wrapper, ...) | Libraries | MIT / Apache-2.0, see each crate |
