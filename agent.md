# agent.md

Guidance for agents working in the Crankshaft superproject. `CLAUDE.md` is the authority for the repo layout, build commands and git rules. This file adds the OBD adapter work and points to the OpenDIAG workspace, which holds the adapter protocol, firmware and hardware references.

## Scope

- This repo: packaging, image build, CI, ADRs and the debug collector.
- `src/crankshaft-core` (C++20 backend) and `src/crankshaft-ui-slim` (UI) are git submodules. Run `git submodule update --init --recursive` before building.
- OBD support lives in core. The design is ADR-0007 (`docs/ADR/ADR-0007-obd-vehicle-data-service.md`).

## Where the adapter knowledge lives

The OpenDIAG workspace is a sibling at `../../opendiag`. Read these before designing or changing OBD code:

- `opendiag/agent.md`: workspace rules, safety context, console debugging and evidence types. It is authoritative for anything that touches an adapter.
- `opendiag/research/`: the ELM327 v2.3 datasheet (`ELM327DSL_v2.3.pdf`) and the notes in `elm327-v2.3-datasheet-notes.md`. Cite the PDF for framing and error text. Do not treat the third-party scan doc as authority.
- `opendiag/opendiag-firmware/docs/at_commands.md` and `manual.md`: the adapter's AT commands and modes.
- `opendiag/opendiag-firmware/main/transport/ble_uart.c`: the OpenDIAG BLE UUIDs (Nordic UART Service).
- `opendiag/opendiag-firmware/main/frontend/slcan/slcan.c`: the SLCAN framing and bit-rate codes.
- `opendiag/OpenCarDev-Diag/crates/android/src/elm327.rs`: the ELM327 link behaviour and its tests. Use it as the reference for expected replies. Under ADR-0007 core connects to the adapter's own protocol layer and does not reimplement it.
- `opendiag/opendiag-firmware/docs/j2534.md` and the `opendiag/j2534*` folders: the J2534 driver.

## Guards for OBD work

These come from `opendiag/agent.md` and apply here:

- Never assume an adapter's mode. Before any step that depends on a mode (ELM327 or SLCAN, protocol, echo, headers, addressing), query the adapter and switch it to the required mode first. Do not rely on what an earlier session left behind.
- Read-only by default. Core sends only commands on the ADR-0007 allowlist. Core must never send pin-control, voltage or boost, programmable-parameter, or mode-switch commands. Clearing trouble codes is a later write path, gated on the write capability and the driving-state check.
- Do not weaken a refusal path (driving state, identity check, allowlist, profile validation) to make a test or workflow pass.
- The adapter's second USB CDC port is its console. Send only the read-only console commands `version` and `rxstat` unless the user says otherwise. The console can change modes and drive pins. Use console logs to settle an ambiguous result (`UNABLE TO CONNECT`, `NO DATA`, `?`, a reply that never comes) rather than guessing from the code.
- Label every result as simulated, captured, emulator or bench or vehicle evidence. Host tests do not establish electrical or timing behaviour.
- Do not infer vehicle coverage, ECU identity or DID meaning from filenames or labels. Record the evidence.
- Do not run flashing, erasing, resetting or pin-driving commands unless the task explicitly authorizes them.

General guards, from `CLAUDE.md` and `_bmad-output/project-context.md`:

- Parse, then validate, then check policy and contract, then execute. Apply no side effect before all three pass.
- A refusal happens before any byte is sent or any state changes. It is logged with a reason code (`command_not_allowed`, `driving_state_blocked`, `profile_invalid`).
- A bad input is dropped and counted. It is never applied in part.
- Reconnect and renegotiation loops are bounded, and each attempt logs its reason code.
- Contract changes are additive, with defaults that keep old clients working. Writes need a capability, and a client without it gets a rejection with a reason code.
- Core must not branch on client identity. It gates on the negotiated protocol version and capabilities.

## Adapter profiles

Adapter-specific details are profile data, not code (ADR-0007, "Adapter profiles"). Built-in profiles are `generic-elm327` (USB serial) and `opendiag`. Custom profiles come from `core.obd.custom_profiles_dir` and may name BLE UUIDs found by discovery. Do not add a vendor name to a code path to make one adapter work. Add a profile, with its evidence, to the ADR and the profile directory.

Status of the adapters listed in ADR-0007:

- Generic ELM327 over USB serial, Bluetooth Classic SPP, BLE and WiFi TCP: transport and link protocol known; the baud rate and BLE UUIDs must be set per device.
- OpenDIAG over USB CDC and BLE: UUIDs confirmed from firmware source. The BLE transport is written but has not run against an adapter. BLE pairing needs the firmware's pairing window (hold the button about 2 s, 60 s window). See ADR-0007, "BLE transport".
- OBDLink: ELM327-compatible with STN extensions; its UUIDs are not confirmed.
- ThinkDiag: ELM327 support not confirmed. It needs a protocol capture before a profile is written.
- SLCAN and J2534: separate link protocols, not yet implemented in core.
- OP-COM (GM cable): reached through the OP-COM J2534 driver (`opendiag/j2534_opcom`), not its own protocol. Tested on one cable, reads only: HS-CAN connect and init worked on the bench (2026-12-26), and all three buses received traffic on a vehicle (2026-12-11). No transmit onto a bus has been tested. K-line and CH-CAN are not supported.

Code status (core, branch `feature/obd-elm327-link`, branched from `develop`):

- Done: the ELM327 link (`src/hal/obd/Elm327Link`, `Elm327Framer`) with the read-only allowlist, `TcpTransport` (`src/hal/transport/TcpTransport`), the USB serial transport (`UARTTransport`, termios), the mode 01 reader for PIDs 0x0D and 0x42 (`src/hal/obd/ObdMode01`), and the OBD service (`src/services/obd/ObdService`). The service publishes `obd/state` and `obd/pid`, runs on a worker thread, and starts only when `core.obd.enabled` is set.
- Done: the profile loader and selection (`src/services/obd/ObdProfile`). Built-in `generic-elm327` (usb) and `opendiag` (usb and BLE), and custom JSON profiles from `core.obd.custom_profiles_dir`. Validation refuses bad UUIDs, the `6E400004` control characteristic, transport mismatches, unknown fields, and any non-empty `allow` list (`allow_not_supported`).
- Done: bounded reconnect (`core.obd.reconnect_max_attempts`, backoff capped at 8 s, each attempt logs a reason code) and stale readings (`core.obd.stale_after_ms`).
- Done: trouble-code reads, mode 03 (stored) and mode 07 (pending), through `obd/dtc/request` and `obd/dtc/result`. Mode 04 stays refused. No captured adapter or vehicle replies exist yet, so the decoder is tested on fixtures only.
- Done: the BLE transport (`src/hal/transport/BleTransport`), which talks to OpenDIAG through BlueZ GATT. It requires a paired device, and pairing is accepted only while the adapter's pairing window is open. The device lookup is shared with the Bluetooth HAL through `src/hal/wireless/BlueZDBusTypes.h`. Tested on a synthetic BlueZ tree only.
- Service start is gated: the profile must resolve, its family must match `core.obd.adapter`, and its transports must include `core.obd.transport`. `usb` and `ble` are implemented. WiFi is refused with `transport_not_implemented`.
- Not done: `obd/discovery/*`, `obd/soc`, the WiFi transport, the OP-COM J2534 transport, and a `link_busy` reason for a BLE session while a USB session holds the link. Discovery can now build on the BLE transport. The BLE and WiFi items need hardware. SoC needs a decision on its read path and vehicle evidence.
- `UARTTransport` tests cover the baud rate, not parity or data bits. A pty driver fixes data bits at 8 and clears PARENB on readback, so those settings can't be checked on a pty.
- The manual SoC spike was removed, so no `core.ev_soc_spike.*` keys exist.

## Coding conventions

These are copied from `opendiag/agent.md` and adapted to core's C++ code. The translation rules and Rust-specific rules there do not apply here.

- Match the style, naming and comment density of the code you change. Comment invariants, protocol constraints and safety reasoning. Do not restate what the code does.
- Do not repeat code. When two paths do the same work, put it in one base function and call it with different parameters. Checks that must always run (the mode check before an adapter exchange, the allowlist before any send, profile validation) belong in the shared path, so no caller can skip them.
- Reuse existing code. Where it cannot be reused as it is, extend or replace it with one implementation that serves both paths, and move the old callers onto it. Do not add a parallel copy beside the original. Examples in core: the `Transport` base class (`src/hal/transport/Transport.h`) and `BluetoothRequestTracker`.
- Keep non-trivial control logic in C++ core, not in QML. QML is presentation only.
- New core source files carry the same `Project: Crankshaft` and GPL copyright header block as the surrounding files (see `src/hal/transport/Transport.h`). Do not add SPDX lines unless the surrounding files use them.
- Keep changes within the requested scope. Present a plan before broad architectural or protocol changes, or any change that touches more than one repository.
- Do not update dependencies, lockfiles or submodule pins unless the change needs it.
- Do not commit generated output, build directories, logs, or adapter configuration.

## Build and test

- Core builds in WSL (Debian) with CI's flags. Run `./build.sh --install-deps` once, then build with `BUILD_TESTS=ON`. Build directories go in the WSL home, not the repo.
- The working commands, run as WSL root (`wsl.exe -d Debian -u root`):
  - `git config --global --add safe.directory <core path under /mnt/c>` once. Without it, git refuses the repo ("dubious ownership") and the format step fails with a misleading `Could not access '*.cpp'`.
  - `BUILD_DIR=$HOME/build-core BUILD_TESTS=ON CODE_QUALITY=ON FORMAT_CHECK=OFF WITH_AASDK=1 VERSION=0.0.0-dev ./build.sh --clean`
  - The test binary is `$HOME/build-core/tests/crankshaft-core-tests`. Run it directly to get per-test output.
- From Git Bash, set `MSYS_NO_PATHCONV=1` before `wsl.exe`, or Git Bash rewrites `/mnt/c/...` paths. Long runs go in the background, with the log in the scratchpad.
- Baseline on `feature/obd-elm327-link` (commit `53d980c`): 219 tests, 218 pass, 1 skipped (`AudioRouterTest.InitializeReturnsFalseAfterBackendDisappearsAndShutdown`, which was already skipped before the OBD work).
- `build.sh`'s format check runs `git diff --exit-code` on the working tree, so it fails on any uncommitted change. Run it with `FORMAT_CHECK=OFF` for uncommitted work, and check formatting separately with clang-format.
- Core has no `.clang-format`. Match the surrounding code's style.
- The Docker-in-WSL rule in `opendiag/agent.md` applies to the OpenDIAG repos only.
- A MSVC toolchain is present on the Windows host, but core needs Qt, GStreamer and AASDK. Build core in WSL, not on Windows.

## Git and commits

- `CLAUDE.md` governs: feature branches only, never push to `main` or `develop`, explicit refspecs, commit only when asked, and no signing bypass.
- Attribution: commit messages and PR descriptions carry no attribution lines, including no `Co-Authored-By` and no `Claude-Session`.
- Commit messages describe the change and what was verified. Mention the test counts and the build flags, and say what was not run (for example, clang-format).
- The superproject and each submodule are separate repositories. Do not make a commit that spans them.
- The OpenDIAG repos have their own rule: never commit or push there. Leave edits in the working tree and write the suggested message to `COMMIT_MESSAGE`. That rule is not part of this repo's workflow.

## Decisions and plans

- Architecture decisions go in `docs/ADR/`. OBD decisions go in ADR-0007.
- When the adapter list, the profile format or the read-only rules change, update ADR-0007 and this file together.
- UI changes need a mockup before they are built (the `opendiag/agent.md` rule). That applies to any OBD screen in the UI.
