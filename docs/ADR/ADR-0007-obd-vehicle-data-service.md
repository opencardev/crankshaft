# ADR-0007: OBD Vehicle Data Service in Core

- Status: Proposed
- Date: 2026-12-27
- Deciders: OpenCarDev maintainers (draft for review)
- Technical Story: OBD-II access from core for diagnostics, configuration and vehicle data, including EV state of charge ([issue #99](https://github.com/opencardev/aasdk/issues/99))
- Tags: architecture, obd, transport, adapters, safety, websocket, configuration

## Context

Core has no OBD-II access today. Three features need it:
- **Diagnostics:** read trouble codes and freeze-frame data. Clearing codes is a later write path.
- **Configuration:** read vehicle identity and capabilities, and tune behaviour per vehicle.
- **Vehicle data:** state of charge (SoC) for EVs that do not report it to Android Auto (issue #99). ABRP already reads SoC over a BLE OBD dongle.

The protocol work is largely done elsewhere. The `opendiag` workspace (sibling to this repo) has:
- **`OpenCarDev-Diag`** (Rust): a `Transport` port in `crates/core/src/transport.rs`, a J2534 transport in `crates/transports`, and an ELM327 link in `crates/android/src/elm327.rs` (about 570 lines of code, with about 55 tests against a scripted pipe). The ELM327 transport is planned for desktop but not yet built.
- **`opendiag-cli`** (Rust): a library and CLI for OBD-II, UDS and J2534, with a transport boundary in `src/link.rs`.
- **`opendiag-firmware`** (ESP-IDF, ESP32-S3): the OpenDIAG adapter. It exposes an ELM327 data link and a switchable SLCAN data link over USB CDC and BLE, a console on a second CDC port, and a J2534 driver. Both data links start in ELM327 and return to it when the client disconnects.

Constraints from the project rules:
- Core is a multi-client backend. OBD data goes out as topics, and clients never get backend-specific branches.
- Every topic needs a schema, a capability requirement, idempotency and rejection semantics. Contract changes are additive.
- A new runtime dependency is reflected in CMake detection, packaging lists and runtime install paths.
- Config toggles need a safe default and operator guidance.
- External input is untrusted. Parse, validate, check policy, then execute.

Hardware and safety facts:
- The OpenDIAG firmware can drive programming voltages and pin outputs on the OBD connector (high-side and low-side drivers, and a boost converter). Its own documentation warns that a vehicle can be left undriveable without warning. Core must not be able to reach those controls in read-only mode.
- SoC is not a standard OBD-II PID. It is manufacturer-specific, so each supported vehicle needs its own profile.
- Driving state is available from Android Auto's driving-status sensor. Writes must be gated on it.

## Decision

### Transports and adapter families

Core supports these transports (data links) and adapter families. The matrix is the target, not a commitment to build all of it at once.

| Adapter family | Transports | Notes |
|---|---|---|
| ELM327 (generic clone), USB serial | USB serial (the clone's USB-to-serial bridge chip, which varies by clone) | Plain serial link with no pairing or network. The profile sets the baud rate and the port match. |
| ELM327 (generic clone), wireless | Bluetooth Classic (SPP), BLE, WiFi (TCP) | Most cheap clones. WiFi clones default to 192.168.0.10:35000 in most sources, but vendors differ, so the profile sets it. Some factory firmware opens an open AP (`VLINK`, no password), so WiFi must be opt-in and the profile must say so. BLE serial UUIDs vary by clone (a common pair is 0xFFF0/0xFFF1 in third-party code, unverified), so each profile gives them or core discovers a write and notify pair at runtime. |
| OBDLink (STN, ELM327-compatible) | Per model, to confirm from vendor docs (Bluetooth Classic and BLE are both listed for OBDLink models) | Speaks the ELM327 AT command set plus STN extensions, so it can reuse the ELM327 link client with its own allowlist entries. BLE uses a custom serial service. Its UUIDs are not confirmed. Firmware updates go through the OBDLink app, not core. |
| ThinkDiag (Thinkcar) | Bluetooth, classic or BLE (unconfirmed) | Pairs with its own app. ELM327 compatibility is not confirmed. Needs a protocol capture before a profile is written. |
| OpenDIAG | USB CDC (port 0), BLE (Nordic UART Service) | The data link is ELM327 by default and can be switched to SLCAN. The BLE service is `6E400001-B5A3-F393-E0A9-E50E24DCCA9E`, with write `6E400002-…` and notify `6E400003-…` (from `main/transport/ble_uart.c`). Advertised name `OpenDIAG`. The data characteristics require encryption, so the device has to be paired first (ADR-0006). Core never writes the control characteristic `6E400004-…`. Implemented as `BleTransport` (see **BLE transport**). |
| SLCAN (Lawicel) | USB serial, BLE | Raw CAN access. Read-only use only in v1. |
| J2534 (PassThru) | USB (through the vendor driver) | Loaded at runtime. A Linux arm64 driver zip exists in the workspace. |
| OP-COM (GM cable), through the OP-COM J2534 driver | USB: FTDI serial (VCP) or D2XX, through the J2534 driver | Raw CAN cable with its own framing. The driver does the ISO 15765 work on the host, so core only calls PassThru. Reaches HS-CAN (OBD pins 6 and 14, 500 kbit/s), MS-CAN (pins 3 and 11) and single-wire CAN (pin 1, 33.3 kbit/s). MS-CAN and single-wire receive was seen on a vehicle (reads only). K-line, J1850 and CH-CAN are not supported. Transmit is off by default (`AllowTransmit=0`). The firmware needs one byte per write and a 1 or 2 ms latency timer. HS-CAN is limited to about 300 frames per second. Tested on one cable (firmware 1.99) on the bench and in a vehicle, reads only. |

WiFi is not an OpenDIAG transport. It is the TCP link used by generic ELM327 WiFi adapters. I haven't confirmed that the OpenDIAG firmware has a WiFi data link. The `wifi` string in `main/main.c` may only be the updater.

Layering in core, in three independent parts plus the service:
- **Transport:** how bytes move. Reuse the existing `Transport` base class (`src/hal/transport/Transport.h`) rather than adding a second port. `UARTTransport` is a stub today (every serial call is a TODO), so it needs a real implementation. Transports: USB serial and Bluetooth SPP (Qt SerialPort or RFCOMM), BLE GATT (over BlueZ D-Bus, reusing the Bluetooth HAL), WiFi TCP, and J2534 through `dlopen`.
- **Link protocol:** how commands and replies are framed. One ELM327 text client serves every ELM-based adapter: send a command, read up to the `>` prompt, split the lines, and decode the hex the adapter returns. SLCAN and J2534 are separate link protocols over the same transports. Core does not reimplement the adapter's protocol logic: no OBD protocol search, no ISO-TP or CAN framing, no K-Line initialisation.
- **Adapter profile:** what differs between vendors, as data. A profile holds the adapter family, the transports it exposes, the device name to match, the BLE service and characteristic UUIDs, init quirks (echo, line feeds, timeouts), and any vendor AT commands to add to the allowlist. Core selects a profile by `core.obd.profile`. It does not branch on vendor names in code. A new ELM-based vendor is a new profile, not new code.
- **OBD service:** owns one adapter at a time. Polls PIDs, decodes them through vehicle profiles (SoC and similar), and publishes `obd/*` topics. Adapter profiles and vehicle profiles are separate things.

### BLE transport (OpenDIAG)

`BleTransport` (`src/hal/transport/BleTransport`) is a `Transport` that talks to a BLE adapter through BlueZ GATT over the system D-Bus. It uses the object lookup in `src/hal/wireless/BlueZDBusTypes.h`, which the Bluetooth HAL shares. It adds no dependency, since `Qt6::DBus` is already linked.

`open()` runs these steps in order, and each failure returns one reason code:
1. Find the device by address among BlueZ's managed objects (`device_not_found`).
2. Require `Paired` (`not_paired`). Core does not start pairing. The user pairs during the adapter's pairing window.
3. Call `Connect` if the device is not connected (`connect_failed`).
4. Wait for `ServicesResolved` up to a timeout (`services_not_resolved`).
5. Find the service and the write and notify characteristics by UUID under that device (`gatt_not_found`).
6. Start a notification thread, subscribe to `PropertiesChanged` on the notify characteristic, then call `StartNotify` (`subscribe_failed`, `notify_failed`).

Notifications are queued on the notification thread, so `read()` never runs D-Bus code. Writes use `WriteValue` with type `command` (write without response) when the profile says `without_response`. `close()` stops notifications and calls `Disconnect`.

OpenDIAG firmware constraints (`opendiag-firmware`, `main/transport/ble_uart.c` and `docs/manual.md`):
- Pairing is Just Works, with LE Secure Connections and bonding. There is no PIN.
- Pairing is accepted only while the adapter's 60-second pairing window is open. The window opens when the button is held for about 2 seconds. Outside it, an unbonded peer is dropped before it can pair.
- The adapter stays silent until its first pairing. After that it advertises only to bonded identity addresses. A bond that one side has forgotten fails encryption, and recovery is to forget the device on both sides and pair again.
- If a phone re-pairs while the window is open, the adapter deletes its old bond. Outside the window it refuses re-pairing.
- Notifications are split to the negotiated MTU minus 3.
- The adapter has one data link, and the first client to connect gets it. A BLE session gets no replies while a USB session holds the link. The adapter resets to ELM327 defaults on each disconnect, which the init sequence covers.
- The control characteristic `6E400004-…` is never written. Profile validation refuses it for both write and notify.

### Adapter profiles: built-in and custom

Built-in profiles ship with core:
- `generic-elm327`: ELM327 clone on USB serial. The profile sets the port match and the baud rate.
- `opendiag`: the OpenDIAG adapter, on USB CDC (port 0, ELM327 link) and BLE (Nordic UART Service, UUIDs in the adapter table). Its extended pin-control and boost commands are never in `allow`.

Operators add custom profiles for other adapters, so a new vendor does not need a core release.

Profile file format: one JSON object per file, in the directory named by `core.obd.custom_profiles_dir`. Fields:
- `id`: unique, lowercase, `[a-z0-9-]`. A custom id cannot replace a built-in id.
- `family`: `elm327`, `slcan` or `j2534`.
- `transports`: a list from `usb`, `bt_spp`, `ble`, `wifi`.
- `ble`: `name_prefix` (optional), `service_uuid`, `write_uuid`, `notify_uuid`, `write_mode` (`with_response` or `without_response`). Each UUID is a full 128-bit UUID in canonical form.
- `wifi`: `host` and `port`. Off unless `wifi` is in `transports` and `core.obd.wifi_enabled` is set.
- `init`: `echo`, `linefeeds` and `timeout_ms`, using the ELM327 AT commands.
- `allow`: extra AT or vendor commands the profile may send, each checked against the read-only policy below.

Validation at load: a file is parsed and validated before it can be selected. An invalid file is skipped, and the reason is logged with a reason code (`profile_invalid`). It is never partly applied. A profile is refused if any of these hold:
- a UUID is not a valid 128-bit UUID;
- `allow` contains a write-class command (the pin, voltage, programmable-parameter and mode-switch commands from the read-only policy);
- a characteristic is the OpenDIAG control characteristic `6E400004-…`, or any other UUID the core denylist names as a control channel;
- the `transports` list does not match the transport that was actually connected.

Scan and specify (discovery): a client can ask core to scan for BLE devices and inspect one device's GATT table, so the user can fill in the UUIDs.
- Topic `obd/discovery/request` starts a scan or inspects one address. It is refused unless `core.obd.enabled` is on.
- Topic `obd/discovery/result` lists the devices found, and for one device, its services and characteristics with their properties (read, write, write-without-response, notify).
- Discovery only reads. It never writes to a characteristic. Encrypted characteristics need pairing first (ADR-0006), and discovery reports that instead of starting pairing on its own.
- Core fills in a suggested profile from a discovered device: a write characteristic and a notify characteristic in one service. The user confirms it before it is saved to the profile directory.

Selection: `core.obd.profile` names a built-in or custom id. A custom profile whose file is missing or invalid is never selected, and core stays in the no-OBD state.

### Read-only policy

Read-only is the default, and it is enforced by an allowlist, not by convention:
- The allowlist has three parts: the setup AT commands (`ATZ ATI ATE0 ATE1 ATL0 ATL1 ATS0 ATH0 ATRV ATDP ATDPN`), mode 01 PID reads (`01xx`), and trouble-code reads in mode 03 (stored) and mode 07 (pending). Mode 09 is not allowed yet. Anything else is refused with `command_not_allowed` before any byte is sent.
- Any command that changes pins, voltages, programmable parameters or the adapter's mode is refused before it is sent. This includes the OpenDIAG pin-control and boost commands, and the J2534 pass-through mode switch.
- Writes (for example clearing trouble codes, mode 04) need a separate capability and are refused while the vehicle is driving. Until that exists, mode 04 is refused by the allowlist.
- OP-COM: core never sets the driver's `AllowTransmit` to 1 on its own, and never sends the bootloader protocol (`C1` probe) or changes the adapter's firmware. The OP-COM bench notes say the firmware update path was never sent.

### Trouble codes (DTC)

Stored and pending trouble codes are read with modes 03 and 07. These reads are read-only and go through the same allowlist and link as PID reads.

- Request: topic `obd/dtc/request`, payload `{"kind": "stored"}` or `{"kind": "pending"}`.
- Result: topic `obd/dtc/result`, payload `{kind, codes, count, reason, timestampMs}`. `codes` holds strings such as `P0133`. `reason` is empty on success.
- A request that cannot run is answered at once in the same shape. `reason` is `invalid_kind`, `obd_disabled` (no OBD service is configured) or `obd_not_running` (the service is stopped).
- A link failure during a read publishes the link's reason, or `no_reply`, and triggers the bounded reconnect. An adapter `NO DATA` is a success with an empty `codes` list.

Decoding: the response bytes are joined across lines. `0000` is padding and is dropped. An odd byte count is refused. The top two bits of the first byte select P, C, B or U. Bits 5 and 4 give the first digit, the low nibble gives the second digit, and the second byte gives the last two hex digits.

Limits: decoding assumes the ELM327 layout for modes 03 and 07 with no count byte, and it does not handle ISO-TP multi-frame replies. Neither has been checked against a captured vehicle reply.

### Integration with the Rust code

Core is C++, so the Rust protocol code cannot be linked directly without extra work. Three options:

- **Option A (chosen): connect to the adapter and use its own protocol layer.** The adapter does the protocol work (ELM327 interpretation, SLCAN framing, J2534 PassThru). Core provides the transports (USB serial, BLE through the existing BlueZ code, TCP) and the adapter-specific command handling. Pros: no protocol logic is duplicated in C++ or Rust, the Pi image stays unchanged, and core needs no new toolchain. Cons: behaviour depends on each adapter's firmware, so reply formats must be checked per firmware version.
- **Option B: expose the Rust crates to core through a C ABI.** Pros: one implementation. Cons: adds a Rust toolchain to the core build and to the Pi image, and crosses a language boundary on the data path.
- **Option C: run the Rust CLI as a sidecar process.** Pros: no build change in core. Cons: a second process to supervise, a local protocol between the two, and more failure modes. The ADR-0002 admin API is localhost-only, which does not fit this.

Option A is chosen. Core is a transport client that uses the adapter's own protocol layer, so the code to review in core is the transports and the reply decoding. The Rust test cases in `OpenCarDev-Diag` describe the replies to expect, but nothing from them is reimplemented.

### Scope of the first spike

The spike proves the transport and the read path end to end, with no writes and no SoC profile:
- ELM327 over USB serial, using the OpenDIAG adapter as the bench device.
- Read PIDs 0x0D (vehicle speed) and 0x42 (control module voltage) in mode 01.
- Publish `obd/state` and `obd/pid` topics, and reject any command outside the read-only allowlist.

The SoC profile comes after the spike. Trouble-code reads and the BLE transport have since been added (see **Trouble codes (DTC)** and **BLE transport**).

## Options Considered

Transport choice per adapter family is listed in the matrix above and is not a single decision. The options below are the integration approach (see **Integration with the Rust code**) and the read-only enforcement point.

### Enforcement: allowlist in the framer (chosen)
- Description: Refuse disallowed commands in the framer, before bytes leave core.
- Pros: One choke point for every transport and adapter family.
- Cons: Each new adapter command needs an explicit allow entry.
- Why chosen: It is the only point that every path goes through.

### Enforcement: caller discipline
- Description: The OBD service only sends commands it knows are safe.
- Pros: No allowlist to maintain.
- Cons: Not enforced. One bad caller can reach pin control.
- Why not chosen: Does not meet the safety requirement.

## Rationale

The transport layer and the read-only policy are the same whichever adapter wins, so the decision here is the layering and the policy. Keeping OBD in core, not in the UI, keeps the core/client split from ADR-0001: any client reads the same `obd/*` topics.

Connecting to each adapter's own protocol layer keeps the core build unchanged and avoids a second copy of the protocol logic. The alternatives add a build dependency or a process, which would also need their own rollout and supervision.

## Consequences

### Positive
- One OBD source for diagnostics, configuration and EV SoC.
- Works with generic ELM327 and with the OpenDIAG adapter, which is the project's own hardware.

### Negative
- Adapter firmware behaviour varies by version. Core has to handle each adapter's reply formats and error replies.
- New runtime dependencies on the Pi (serial access, BLE via BlueZ, J2534 driver loading).
- Adapter behaviour varies, so bench and in-car testing are required.

### Neutral / Follow-on
- The manual SoC spike (`core.ev_soc_spike.*`) was removed and never committed. SoC comes from the `obd/soc` topic, once an OBD source exists.
- An operator playbook entry is needed for the OBD config keys.

## Compatibility and Migration

- New topics are additive. Old clients ignore them.
- The OBD capability is advertised in `client_hello` only when the protocol version supports it.
- Writes need a new capability. Clients without it get a rejection with a reason code.
- Rollout: phase 1 is read-only in permissive mode (publish only). Phase 2 adds writes behind a capability and a driving-state check.

## Security and Reliability Considerations

Failure modes:
- **Adapter disconnects mid-poll:** bounded reconnect with backoff. Each attempt logs a reason code.
- **Malformed adapter response:** parsed and validated before publishing. Invalid values are dropped and counted.
- **Disallowed command requested:** refused before any byte is sent, with reason `command_not_allowed`.
- **BLE peer not paired, or keys out of step:** `open` refuses with `not_paired`, or fails at connect, service discovery or notify, and logs which step failed. The adapter drops an uninvited peer before it can pair.
- **Write requested while driving:** refused before any byte is sent, with reason `driving_state_blocked`.
- **Stale value:** each `obd/*` value carries a timestamp. Publishing stops once the source is older than `stale_after_ms`. The last value is never presented as current.

Observability:
- Logs: connection state, reconnect attempts, rejected responses, refused commands and refused writes, each with a reason code.
- Topic `obd/state`: transport status, adapter family and last-good timestamp.

Degradation: when OBD is unavailable, core behaves as it does today. No feature depends on OBD being present.

## Implementation Notes

Repositories and modules:
- `src/crankshaft-core`: a transport port, the framers, the OBD service, WebSocket topics in `WebSocketServer`, and the allowlist.
- `CMakeLists.txt` and packaging lists: serial access and the J2534 loader. BLE uses `Qt6::DBus`, which is already linked for the Bluetooth HAL.
- `opendiag` (reference only): `OpenCarDev-Diag/crates/android/src/elm327.rs`, `opendiag-cli/src/link.rs`, and the firmware docs under `opendiag-firmware/docs/`.

Proposed config keys (defaults in brackets):
- `core.obd.enabled` [false]
- `core.obd.adapter` ["none"]: link protocol: `elm327`, `slcan`, `j2534`, or `none`
- `core.obd.profile` ["none"]: adapter profile id, built-in (`generic-elm327`, `opendiag`) or custom. Each profile names its family and transports, so `adapter` and `transport` must agree with it or the service refuses to start.
- `core.obd.custom_profiles_dir` [""]: directory of custom profile JSON files. Empty disables custom profiles. Operator guidance: put one `.json` file per adapter in the directory, then restart core. Invalid files are skipped and logged.
- `core.obd.wifi_enabled` [false]: allows WiFi (TCP) adapter transports. Off by default because some clone firmware opens an open AP.
- `core.obd.transport` ["none"]: `usb` and `ble` are implemented. `wifi` is refused with `transport_not_implemented`. `none` disables OBD.
- `core.obd.device` [""]: the serial device path for `usb`, or the BLE address for `ble`. Use the address BlueZ shows after pairing. `host:port` is reserved for WiFi.
- `core.obd.baud_rate` [38400]: serial speed for USB adapters. Must be one the serial transport accepts.
- `core.obd.poll_interval_ms` [1000]
- `core.obd.stale_after_ms` [5000]
- `core.obd.reconnect_max_attempts` [5]
- `core.obd.writes_enabled` [false]

Topics. Implemented: `obd/state`, `obd/pid`, `obd/dtc/request`, `obd/dtc/result`. Not yet implemented: `obd/soc`, `obd/command_rejected`, `obd/discovery/request`, `obd/discovery/result`.

## Validation

- Unit tests for each framer: ELM327 prompt and line handling, SLCAN frame parsing, and malformed input.
- Allowlist tests: every disallowed command is refused before any bytes are sent. Modes 03 and 07 are allowed, and mode 04 is refused.
- DTC tests: the decoder (prefixes, padding, odd byte counts), the request refusals (`invalid_kind`, `obd_disabled`, `obd_not_running`), and reads through a scripted transport (success, NO DATA, `?`, link lost).
- BLE tests: device and GATT lookup on a synthetic BlueZ object tree, the notification buffer, and a closed transport refusing I/O. No test has run against an adapter.
- Custom profile tests: a valid file loads; a bad UUID, a write-class `allow` entry, the control characteristic, or a transport mismatch is refused, and nothing from a refused file is applied.
- Discovery tests: a fake GATT tree produces the expected services and properties, and discovery sends no writes.
- Contract tests: positive path, unknown topic, and a capability-gated write.
- Negative tests: malformed response, adapter disconnect, refused write while driving.
- Reply-decoding fixtures: replies captured from the OpenDIAG firmware, and the examples in the ELM327 datasheet (`opendiag/research/ELM327DSL_v2.3.pdf`).
- Bench test with the OpenDIAG adapter over USB, then an in-car test on a stationary vehicle.
- Success: PID values match the vehicle's own display within the stale window. Rollback trigger: any command outside the allowlist reaches the adapter, or a value is published after its source went stale.

## Open Questions

- Option A (connect to the adapter) is chosen. Confirm that B (Rust C ABI) and C (sidecar) are no longer needed.
- Does the OpenDIAG firmware have a WiFi data link, or is WiFi only for generic ELM327 clones?
- Resolved: the OpenDIAG BLE UUIDs are taken from `main/transport/ble_uart.c` (see the adapter table). Other vendors' UUIDs are needed per profile when they are added.
- Is the J2534 driver loadable on the Pi? The Linux arm64 zip exists, but it has not been tested here.
- Which vehicle is the first SoC target?
- OBDLink: which models and transports are in scope, and what are their BLE service and characteristic UUIDs? Get them from the vendor docs or a GATT dump (nRF Connect) with the adapter connected.
- ThinkDiag: does it speak ELM327 at all? Get a Bluetooth capture or the vendor's protocol docs before writing a profile. If it does not, it is out of scope for the link-protocol layer.
- Generic clones: which BLE UUIDs, and does the target clone use Bluetooth Classic SPP or BLE? Each profile needs a real device to test against.
- WiFi clones: is the open AP acceptable for an in-car system? If not, WiFi stays off by default and is only enabled by an explicit profile.
- BLE while a USB session holds the link: the read times out with no reason of its own. Decide whether core should report a `link_busy` reason.
- BLE address: does BlueZ show the adapter's identity address after pairing, so that `core.obd.device` can come from `bluetoothctl devices`? Not checked on a Pi yet.
- Trouble codes: confirm the response layout for modes 03 and 07 (count byte, ISO-TP multi-frame) against a vehicle capture.
- Decided: the OP-COM is reached through the OP-COM J2534 driver (its ISO 15765 engine runs on the host, so core only calls PassThru). Core does not reimplement its framing or ISO-TP. The driver's Linux packages (armhf and arm64) still need a test on the Pi before this is relied on.

## References

- ADR-0001: Core/client split architecture
- ADR-0002: WebSocket core-client transport
- ADR-0006: Bluetooth pairing agent (BlueZ stack reused for BLE)
- `opendiag/OpenCarDev-Diag/crates/core/src/transport.rs`, `crates/android/src/elm327.rs`
- `opendiag/opendiag-cli/src/link.rs`
- `opendiag/opendiag-firmware/docs/index.md`, `docs/manual.md`, `docs/at_commands.md`
- [Issue #99: EV SoC for cars that don't report it](https://github.com/opencardev/aasdk/issues/99)
- `_bmad-output/project-context.md`
