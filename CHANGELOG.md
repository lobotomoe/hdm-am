# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the crate version follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The **crate version is independent of the HDM spec version**. The spec revision each release targets
is recorded below and exposed in code as `hdm_am::SPEC_VERSION`.

## [Unreleased]

## [0.8.0] — 2026-12-17

Still targets HDM integration spec **v0.7.3**. Breaking for library users: two `TaxationKind`
variants are renamed (see Changed).

### Added
- **A simulated device.** `hdm simulate` runs one on a local port, and the library exposes it as
  `hdm_am::simulator` behind the `simulator` feature. It speaks the device side of the protocol
  (framing, both encryption phases, per-session sequence numbers), keeps the receipts it registers
  so they can be looked up and returned, and answers the device's own response codes for a wrong
  PIN, an unknown department, a missing ADG code, an underpaid receipt or a second return. Typing
  `refuse <code>` or `lose` makes it refuse its next operation, or carry it out and drop the
  answer. It is for developing an integration with no cash register at hand: amounts are plain
  arithmetic and nothing is sent to the tax authority.
- **Typed firmware codes** in `VendorErrorKind`: `410` simple receipt not allowed, `501` no
  connection to the tax authority's server, `502` no internet, `612` request too large for the
  device (30 KB, the limit of spec v0.7 to v0.7.2), `613` cashless only with a buyer TIN, `614`
  cashless only by device settings, `615` cashless only over 300 000 AMD. `501` and `502` are
  retryable. None of them has been seen on the N950.

### Changed
- **Socket timeouts may now be up to 600 seconds** in the CLI, the bridge and the app (was 50).
  The old cap was attributed to the spec, but spec §4.2 step 7 limits the request *size*, not the
  response time. The default stays 50 seconds; a receipt paid by card through the device's own
  payment program (`use_ext_pos: false`) waits for the cardholder and may need more. The values
  are now `hdm_am::DEFAULT_TIMEOUT_SECS` and `hdm_am::MAX_TIMEOUT_SECS`.
- **Requests over 50 000 bytes are refused before sending** (`Error::PayloadTooLarge`, limit
  `hdm_am::client::MAX_REQUEST_PAYLOAD_BYTES`), per spec §4.2 step 7 (50 KB since the 2025
  editions; 30 KB in v0.7 to v0.7.2, 20 KB before). The client previously checked only the 2-byte
  frame length (65 535).
- **Breaking:** `TaxationKind::ProductionLicensee` and `TaxationKind::Patented` are renamed
  `PatentFee` (4) and `FixedFee` (5), matching the spec's «արտոն. վճար» and «հաստատգ. վճար». The
  wire codes are unchanged.
- **`@hdm-am/client` zod schemas reject fractional values in integer fields** (ports, ids,
  timeouts, codes): the generator now emits `zod.int()` for `type: integer`. Before, a value such
  as `port: 1.5` passed the client and was refused by the bridge.
- **Development needs Node 22.18 or later** (CI moved from 20, which is out of support). The
  published packages still declare Node 18 or later.

## [0.7.0] — 2026-07-17

Still targets HDM integration spec **v0.7.3**. The core `hdm-am` library API is unchanged from 0.6.0;
this release adds tooling around the CLI, bridge, distribution, and docs.

### Added
- **Self-update.** `hdm update` and `hdm-bridge update` update the binary in place, and the release
  installers now bundle a standalone updater (`hdm-am-cli-update` / `hdm-am-bridge-update`) as a
  fallback. Both read the cargo-dist install receipt, so they work only for installs done via the
  release installer scripts; other installs (a `cargo install` build, a hand-copied binary) get a
  clear error instead of guessing.
- **OpenAPI examples and descriptions.** Every bridge operation in `docs/openapi.json` (and the live
  `/docs` explorer) now carries a task-oriented description and a worked request/response example.

### Changed
- **`hdm-bridge` CLI** gained an optional `update` subcommand. The existing `hdm-bridge [flags]`
  interface is unchanged (server flags are flattened onto the top level).
- **README** restructured to lead with installation and a quick start (per-OS instructions and a
  version-aware "Updating" section), with all protocol/reference material moved below.
- **Windows install hardened.** The PowerShell one-liners force TLS 1.2 so downloads work on older,
  unpatched machines; a Windows troubleshooting section was added; and static MSVC-CRT linking is
  pinned so the binaries never depend on the Visual C++ Redistributable.

### Build
- Building the CLI or bridge **from source** now requires `cmake` and a C compiler (a transitive
  dependency of the self-updater compiles native code). The prebuilt binaries are unaffected.

## [0.6.0] — 2026-06-29

Still targets HDM integration spec **v0.7.3**.

### Removed
- **The credential-less probe / `identify` capability, in full.** It sent a bogus operation-1
  frame and read back only the response header, leaving the connection half-read with no clean
  logout — which wedges some single-session fiscal devices in the field (the "never reaches device
  state" assumption did not hold on real hardware). Removed across every layer: `hdm_am::identify`,
  `hdm_am::HdmIdentity`, and `Error::NotHdm` from the core crate; the `probe` CLI subcommand; the
  `POST /v1/probe` bridge route and `Device::probe`; the desktop/mobile app's Probe screen; and the
  `useProbe` React hook plus its generated TypeScript client bindings. **Breaking.**

### Changed
- **Wire framing version reverted to `05`.** 0.5.3 shipped `07`; the v0.7.3 spec documents `05` as
  the request-header framing version, so we follow the spec. The device accepts both, so this is a
  conformance choice, not a compatibility fix.

## [0.5.3] — 2026-06-29

Still targets HDM integration spec **v0.7.3**.

### Fixed
- **Wire framing version is now `07`, not `05`.** The request header advertised framing version
  `05`; the v0.7.3 integration manual prints `05` in its request-header table, but that header is
  stale and should read `07` (confirmed by the integrator). The crate now sends `07` to track the
  spec minor version. Verified end-to-end against a live Newland N950 (firmware 1.1.3): all 16
  operations plus the unauthenticated probe succeed, and the device accepts both `05` and `07`.
  No public API change.

## [0.5.2] — 2026-06-29

Still targets HDM integration spec **v0.7.3**.

### Added
- **Wire-capture hook (`WireObserver`).** `Client::with_observer` / `set_observer` install an
  observer that receives every request/response exchange — the request plaintext, the exact framed
  bytes on the wire, the response header, the response ciphertext, and the decrypted response
  plaintext — for diagnostics and audit. `on_request` fires *before* the response is read, so a
  request whose reply never comes (a wedged single-session device) is captured together with a
  `Failed` outcome carrying the transport error; framed replies arrive as `Received` for any code,
  including non-200. The bytes are handed over **unmasked** (the password, PIN, and session key are
  visible): redaction, retention, and access control are the consumer's policy, since a masked
  capture is useless for the failures this exists to diagnose. The crate's own `log` output stays
  redacted regardless. No behaviour change when no observer is installed.

## [0.5.1] — 2026-06-29

Still targets HDM integration spec **v0.7.3**.

### Fixed
- **Session is now invalidated after reconnect-class errors, not only relogin-class ones.** After a
  §4.10 "device closes connection" code (e.g. `104` bad sequence number, `103`, `155`) or a transport
  failure, the device has torn down the session server-side. `Client` now clears its session key in
  that case too, so `is_logged_in()` no longer reports a session the protocol has already ended.
  Regression test added.

### Documentation
- **`Client` threading docs spell out device-level serialisation.** The HDM is single-session: the
  consumer must funnel *every* path that touches a given device — including background availability
  probes and scheduled syncs — through one serialisation point (`Mutex<Client>`, a single owning
  task, or a one-slot pool), cross-process where applicable. A single `Client` is already protected
  by `&mut self`; the unguardable risk is a second connection to the same device.

## [0.5.0] — 2026-06-23

Still targets HDM integration spec **v0.7.3**.

### Fixed
- **`GetReturnableReceiptRequest` (op 10) response now decodes against real hardware.** A live Newland
  N950 (fw 1.1.3) returns almost every numeric field as a JSON **string** (`"40.00"`, `"3"`, `"232"`)
  rather than a number, and sends `"totals":null` (not `[]`) for simple/prepayment receipts. The
  previous strict typing failed to deserialize a valid 200 body (it errored on the first string-typed
  integer, `cid`). `ReturnableReceiptResponse` / `ReturnableReceiptItem` now use string-or-number
  tolerant deserializers for every integer/decimal field and a null-tolerant decoder for `totals` /
  `eMarks`; output still serializes as numbers. Verified end-to-end against the live device. This
  makes op 10 usable as a pre-refund returnability check (a 200 means returnable; server code
  185/174/155/156 means not yet — post-sale sync pending).

## [0.4.0] — 2026-06-19

Still targets HDM integration spec **v0.7.3**.

### Fixed
- **Operation codes 6 and 10 were swapped.** Per the spec's operation-codes table (§4.4.1), wire
  code **6** is *print return receipt* and code **10** is *get returnable receipt* (the read-only
  lookup). The crate had them reversed because the spec describes them in section order (§4.5.6 get,
  §4.5.7 print), which is the reverse of the code assignment. `PrintReturnReceiptRequest` now sends
  op 6 and `GetReturnableReceiptRequest` op 10; a regression test pins both. The hardware-test matrix
  rows for these two operations in `README.md` were captured with the codes swapped and are now
  flagged as needing re-test.
- **Spec translation (`docs/spec.md`) corrections.** The operation-codes table had codes 6/10 and
  12/13 swapped, and rendered the recurring qualifier *"(պահանջվում է ընթացիկ սեսիա)"* ("requires an
  active session") as the invented phrase *"(kept for backward compatibility)"* / *"(requires the
  updated version)"* on ~39 lines. Response code **196** (*"Այլ երկրի ծածկագիր"*, an eMark from
  another country) was mistranslated as "other unknown error".

### Changed
- **`ServerErrorKind::OtherUnknownError` renamed to `ForeignCountryEmark`** (code 196) to match its
  real meaning. Breaking for any consumer matching on that variant.
- Human-facing operator listings now resolve assigned department IDs to department names and tax
  regimes in the CLI, native app, and web demo. Missing operator/department names are rendered
  explicitly as `[operator name not provided]` / `[department name not provided]`.

## [0.3.0] — 2026-06-13

Still targets HDM integration spec **v0.7.3**.

### Added
- **`format_receipt` — render a fiscal receipt as human-friendly text.** The device prints the legal
  receipt itself and returns only structured identifiers, so this reconstructs a faithful *summary*
  from the request/response pair (`hdm_am::format_receipt(&PrintReceiptRequest, &ReceiptResponse)`).
  Returns a width- and locale-agnostic `ReceiptLayout` of semantic `ReceiptLine`s with the device's
  own Armenian labels (Գ/Հ = registration number, ԱՀ = serial, ԿՀ = receipt number); render it with
  `ReceiptLayout::to_plain_text(width)` (or `Display` at `DEFAULT_WIDTH`). Not a pixel clone of the
  government layout — per-line VAT and taxation captions depend on data outside the pair and are
  omitted. `hdm receipt` now prints the rendered receipt instead of a field dump.
- **OpenAPI 3.1 document for the bridge.** Assembled from the same `schemars`-derived schemas the
  handlers serialize (`cargo run -p hdm-am-bridge --example dump-openapi --features schema`),
  committed at `docs/openapi.json` and CI-checked with `--check`, served at `GET /v1/openapi.json`,
  and rendered as a Scalar API explorer at `GET /docs`.
- **TypeScript/JavaScript packages and apps** generated from that document, with their own CI job
  (`gen:check`, typecheck, lint, test, build):
  - `@hdm-am/client` — isomorphic, zero-dependency client (one typed method per operation, typed
    `HdmBridgeError`/`HdmTransportError`), types generated by `openapi-typescript`.
  - `@hdm-am/react` — provider and typed query/mutation hooks over the client (`react` peer dep only).
  - `demo` — a private Vite + React + shadcn/ui app under `apps/demo` that drives a real device
    from the browser.

## [0.2.0] — 2026-06-08

Still targets HDM integration spec **v0.7.3**.

### Added
- `hdm-am-bridge` (binary `hdm-bridge`): a localhost HTTP server that exposes the protocol to a
  browser over CORS — one `POST /v1/<op>` per operation, a configured default device with optional
  per-request connection override, bearer-token auth, a CORS origin allow-list, the Private Network
  Access preflight header, and single-session serialization. Embeddable via `hdm_am_bridge::serve`.
- `hdm bridge start` / `stop` / `status` / `run` — the CLI supervises the bridge as a background
  process (Unix) with no compile-time dependency on the bridge crate.
- `Deserialize` for the operation request types and the request-only enums (`PrintMode`,
  `FiscalReportKind`, `ReportFilter`), and `Serialize` for `HdmIdentity` — so payloads round-trip
  through JSON (consumed by the bridge).
- Prebuilt cross-platform binaries (`hdm`, `hdm-bridge`) for Linux (x86_64/aarch64), macOS
  (x86_64/aarch64), and Windows (x86_64) via cargo-dist, with shell/PowerShell installers and
  checksums; CI now builds and tests the library, CLI, and bridge on macOS and Windows.

### Changed
- The bridge shuts down gracefully on `SIGTERM` as well as Ctrl-C/`SIGINT`.

## [0.1.0] — 2026-06-05

Initial release. Targets HDM integration spec **v0.7.3** (April 2025).

### Added
- Synchronous `Client<T, S>` over any `Read + Write` transport and any `SequenceProvider`.
- All 16 protocol operations from spec v0.7.3, one typed request/response per operation.
- Wire framing (`ՀԴՄ` magic, fixed header, big-endian length), 3DES-ECB-PKCS7 envelope, SHA-256
  two-key model (password key + session key).
- `probe::identify` — credential-less endpoint fingerprinting, matched on the protocol major version.
- `InMemorySeq` and crash-aware `FileSeq` sequence-number providers.
- Optional `schema` feature: JSON Schema for every payload, generated by `examples/dump-schema.rs`.
- `hdm-am-cli` (binary `hdm`): one subcommand per operation, text or `--json` output.
- Offline spec archive under `docs/history/` (v0.3–v0.7.3) with a wire-protocol changelog.

[Unreleased]: https://github.com/lobotomoe/hdm-am/compare/v0.8.0...HEAD
[0.8.0]: https://github.com/lobotomoe/hdm-am/releases/tag/v0.8.0
[0.7.0]: https://github.com/lobotomoe/hdm-am/releases/tag/v0.7.0
[0.6.0]: https://github.com/lobotomoe/hdm-am/releases/tag/v0.6.0
[0.5.3]: https://github.com/lobotomoe/hdm-am/releases/tag/v0.5.3
[0.5.2]: https://github.com/lobotomoe/hdm-am/releases/tag/v0.5.2
[0.5.1]: https://github.com/lobotomoe/hdm-am/releases/tag/v0.5.1
[0.5.0]: https://github.com/lobotomoe/hdm-am/releases/tag/v0.5.0
[0.4.0]: https://github.com/lobotomoe/hdm-am/releases/tag/v0.4.0
[0.3.0]: https://github.com/lobotomoe/hdm-am/releases/tag/v0.3.0
[0.2.0]: https://github.com/lobotomoe/hdm-am/releases/tag/v0.2.0
[0.1.0]: https://github.com/lobotomoe/hdm-am/releases/tag/v0.1.0
