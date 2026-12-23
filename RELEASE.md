# Releases

Releases are made by the Release workflow (Actions → Release → Run workflow,
with the version bump). It computes the tag, builds the binaries for linux
(amd64, arm64, armv7), darwin (amd64, arm64) and windows (amd64, arm64) and
publishes the GitHub release with the section of this file that matches the
version as its notes. Add the section before running it.

## v0.11.4

**Date:** 2026-12-23
**Previous release:** v0.11.3

No command, flag or exit code is added or changed.

### Changed

- Built on go-canopen v0.12.0 (was v0.11.0) and go-canbus v0.15.0 (was v0.14.1) (go-canopen RELEASE.md, v0.12.0; go-canbus RELEASE.md, v0.15.0).
  - `simulate`: the `stats` of the JSON `summary` record gain `commandEventsDropped`, `busy`, `eventsDropped` and `uploadEventsDropped` for SDO, and `uploadEventsDropped` for USDO (additions only).
  - `simulate`: an SDO or USDO transfer that was open when the simulated node was stopped or reset writes nothing afterwards, also once the node runs again.
  - The other behaviour changes of go-canopen v0.12.0 concern authorizers, dictionary hooks and event handlers of the application, which this tool does not set for its servers.
- The repository follows otfabric/engineering policy 1.11 (was 1.9).

---
## v0.11.3

**Date:** 2026-12-12
**Previous release:** v0.11.2

No command or flag is added or changed.

### Changed

- Built on go-canbus v0.14.1 (was v0.14.0) (go-canbus RELEASE.md, v0.14.1). go-canbus v0.14.1 only moves go-serial to v0.7.0, which this tool already requires since v0.11.2: nothing else changes.

---

## v0.11.2

**Date:** 2026-12-12
**Previous release:** v0.11.1

No command or flag is added or changed.

### Changed

- Built on go-serial v0.7.0 (was v0.5.0) (go-serial RELEASE.md, v0.6.0 and v0.7.0). This reaches the slcan transport (a CAN adapter on a serial line), through go-canbus. Both go-serial releases are additive and slcan opens its port with go-serial's defaults (no flow control), so it behaves as before. On Linux, opening the port also reads the driver's error counters once (`TIOCGICOUNT`), ignoring a port that keeps none.

---

## v0.11.1

**Date:** 2026-12-06
**Previous release:** v0.11.0

No command, flag or output field is added or changed.

### Fixed

- `simulate`: includes the go-canopen v0.11.0 fix for SDO answers after
  an early NMT reset (go-canopen RELEASE.md, v0.11.0, "Fixed"). An NMT
  reset that reached the simulated node while it started, before it
  received NMT commands, could leave its SDO server ignoring every
  request until the next reset. Now the node answers SDO requests after
  its boot-up message.

### Changed

- Built on go-canopen v0.11.0 (was v0.10.1) and go-canbus v0.14.0 (was
  v0.12.0), through go-canbus v0.13.0 (their RELEASE.md files, v0.11.0,
  v0.13.0 and v0.14.0, "Breaking"). None of their breaking changes
  reaches canopenctl's commands:
  - go-canopen moves the frames lost before an RPDO, a PDO, an MPDO or
    an emergency message to the event directly after the gap. canopenctl
    shows no per-event loss; the `dropped` totals count the same.
  - go-canbus deprecates `Subscription.Frames()`; canopenctl does not
    use it. `monitor` and `mpdo` read their subscriptions with `Receive`,
    and their `dropped` totals count the same.
  - go-canbus recovers a panic of an slcan device (`slcan:` interfaces)
    instead of ending the process; it takes effect only if such a device
    panics. canopenctl implements no transport and sets no close timeout.

---

## v0.11.0

**Date:** 2026-12-05
**Previous release:** v0.10.0

No command or flag is added or changed.

### Breaking

- `sdo read --block` from a server that indicates no size and does not
  use the CRC (a third-party device; go-canopen's server always
  indicates the size): a lost acknowledgement now ends the transfer in
  a timeout instead of recovering, because the client can no longer tell
  it from a block lost whole (go-canopen RELEASE.md, v0.10.1,
  "Breaking"). `--retries` repeats the transfer. `sdo write --block` is
  not affected: canopenctl always indicates the size of a download.

### Changed

- Built on go-canopen v0.10.1 (was v0.10.0) (go-canopen RELEASE.md,
  v0.10.1). What that means for canopenctl:
  - `sdo read --block` and `sdo write --block`: a block whose first
    segment was lost is sent again from its first segment instead of
    being skipped. Before, the transfer aborted when the size or the CRC
    was checked, and an upload from a server with neither completed with
    the block missing.
  - `simulate --program`: a master that sends program control (0x1F51)
    as soon as it receives the simulated node's boot-up message is
    served in Pre-operational. Before, a request that arrived before the
    node took Pre-operational after sending the boot-up message could be
    refused with abort 0x08000022. The `ready` record, which follows the
    boot-up, and the state in the `summary` are unchanged.

---

## v0.10.0

**Date:** 2026-12-05
**Previous release:** v0.9.0

No command or flag is added or changed. The `dropped` counts of the
summaries also count what go-canopen's own handler queues dropped.

### Security

- Built on go-canbus v0.12.0 (was v0.11.1), which fixes
  GHSA-m2wv-m64m-9hc9 (a slow `Metrics` callback, log handler or `Block`
  subscriber on the bus reader stopped reception for every subscription).
  canopenctl sets none of them, so its commands were not exposed.
- Built on go-canopen v0.10.0 (was v0.8.0), which fixes
  GHSA-29gv-3f59-4mwc and GHSA-4qg6-xw4h-g225 (go-canopen RELEASE.md,
  v0.10.0, "Security"; affected v0.1.0 to v0.9.0): a slow handler of
  the application no longer holds up the processing of other nodes'
  frames, and the drive's callback queue is bounded. canopenctl's own
  handlers return at once; `simulate` with `--store` writes a file from
  the store, which no longer holds up the simulated node's other
  services.

### Changed

- go-canopen v0.10.0 (go-canopen RELEASE.md, v0.9.0 and v0.10.0). What
  that means for canopenctl:
  - `heartbeat watch`, `emcy watch`, `pdo watch` and `simulate`: go-canopen
    calls their handlers on a delivery goroutine of its own, through a
    bounded queue, instead of on the goroutine that receives the frames.
    The `dropped` field of their summaries, and the line on stderr, now
    also count the events that queue dropped (`EventsDropped`); for
    `heartbeat watch` and `emcy watch` these may belong to nodes that
    are not watched. docs/json-output.md says so.
  - `simulate`: a slow NMT handler, parameter store or clock of the
    simulated node no longer holds up its other services, and `Close` at
    the end of the command returns within go-canopen's bound. The
    command's own handlers are fast, so its output is unchanged. The
    `stats` of the summary carry go-canopen's new counters
    (`eventsDropped`, `handlerAbandoned`, `logsDropped` and others).
- go-canbus v0.12.0 (go-canbus RELEASE.md, v0.12.0): the subscriptions
  of `monitor` and `mpdo watch` (65,536 frames) keep the newest
  frames when full and drop the oldest; before, they dropped the newest.
  Either way the frames are counted in `dropped` as before.

---

## v0.9.0

**Date:** 2026-12-01
**Previous release:** v0.8.4

No command or flag is added or changed.

### Changed

- Built on go-canopen v0.8.0 (was v0.7.2) (go-canopen RELEASE.md, v0.8.0). What that means for canopenctl:
  - **`simulate`: the simulated node reports a new NMT state only once its services are switched.** Its heartbeat, its node guarding answer, the `state` record of `simulate` (`-> operational`, text and JSON) and the state in its `summary` say Operational only once the node's PDOs (and MPDOs) run, and Pre-operational, Stopped or Initialising only once they stopped; while a transition runs the node reports the state it leaves. Before, the node took the state and reported it first and switched its PDOs afterwards, so a master that sent process data, or a SYNC, on the Operational heartbeat could lose it. This is the order of CiA 301 (9.4.2.2.3) and of Lely. `nmt start --wait` against a simulated node therefore returns once its PDOs run, and a master (canopenctl's `boot`, a PLC) can rely on the Operational heartbeat. The `state` record of a transition appears slightly later than before; its fields are unchanged.
  - `simulate`: a state change of the simulated node waits for the one that is running (an NMT command, `--auto-start`, a reset), so two never overlap. A PDO whose configuration is not usable (its mapping names an object the dictionary lacks) stays inactive and the node enters Operational with the usable ones, as before (go-canopen now documents and tests this).
  - `simulate --fd`: a simulated CANopen FD node that receives an NMT stop command (for itself or for all nodes) no longer answers a USDO request that arrives after the command, as v0.8.4 did for SDO. Before, a request received between the command and the node's state change (a slow log handler, a loaded host) could still be answered while the node already reported Stopped. canopenctl sets no NMT Authorizer, so every stop is applied as before.
  - New in the library, not used by canopenctl: `usdo.WithStopFence` (the node sets it on its own USDO server), `usdo.Server.Enabled` and `nmt.WithTransitionHandler`.

---

## v0.8.4

**Date:** 2026-11-30
**Previous release:** v0.8.3

No command or flag is added or changed.

### Changed

- Built on go-canopen v0.7.2 (was v0.7.1) (go-canopen RELEASE.md, v0.7.2). What that means for canopenctl:
  - `simulate`: a simulated node that receives an NMT stop command (for itself or for all nodes) no longer answers an SDO request that arrives after the command. Before, a request received between the command and the node's state change (a slow log handler, a loaded host) could still be answered while the node already reported Stopped. canopenctl sets no NMT Authorizer, so every stop is applied as before.
  - `lss assign-all`: when the Fastscan that selects a device restarts after lost frames, it no longer listens 2, 4 and then 8 times `--window` for the whole attempt. It listens twice the longest time an answer took so far, from 1 to 8 times `--window` (the first query, which every unconfigured device answers, waits up to 8 windows). On a bus that loses frames but answers in time, an assignment keeps the configured window and finishes sooner; a device that answers late (up to twice `--window`) is still found, after one restart. `lss fastscan` and `boot --lss` list devices as before.

---

## v0.8.3

**Date:** 2026-11-30
**Previous release:** v0.8.2

No command or flag is added or changed.

### Changed

- Built on go-canopen v0.7.1 (was v0.6.4) (go-canopen RELEASE.md, v0.7.0 and v0.7.1). What that means for canopenctl:
  - `sdo` commands: an initiate response for the requested object but of another kind than the request (a download confirmation while an upload waits, and the reverse) is ignored as stale instead of ending the transfer with abort 0x05040001. On a bus that repeats and delays frames, a repeated confirmation can no longer confirm a later download whose request was lost. A server that only ever answers with the wrong kind of response now ends in the SDO timeout instead of a protocol error.
  - `simulate`: the simulated nodes run the application's dictionary hooks, handlers and watchers on a goroutine of their own; one that panics or calls `runtime.Goexit` is logged and the service goes on. canopenctl sets no Authorizer, so every request is served as before.
- The release workflow uses otfabric/.github `go-binary-release.yml` v3.9.0 (was v3.8.0), which refuses release notes marked as a draft.

---

## v0.8.2

**Date:** 2026-11-16
**Previous release:** v0.8.1

No command or flag is added or changed.

### Changed

- Built on go-canbus v0.11.1 (was v0.11.0), go-canopen v0.6.4 (was v0.6.3) and go-serial v0.5.0 (was v0.4.1) (go-canbus RELEASE.md, v0.11.1; go-canopen RELEASE.md, v0.6.4; go-serial RELEASE.md, v0.5.0).

---

## v0.8.1

**Date:** 2026-11-15
**Previous release:** v0.8.0

### Changed

- Built on go-canopen v0.6.3 and go-canbus v0.11.0 (were v0.6.2 and v0.10.1). canopenctl does not use the kernel ISO-TP connection, so its commands behave as before.

---

## v0.8.0

**Date:** 2026-11-15
**Previous release:** v0.7.7

### Summary

Input bounds, stream summaries and text output, from the review against
otfabric/engineering policy 1.6. No flag is removed, no default changes,
and JSON output only gains the `dropped` field. An exit code changes where
a command did not do what docs/exitcodes.md says, and for integer flag
values outside the 32-bit range (below).

### Breaking

What scripts see differently (each is described under Fixed):

- A binary concise DCF file above 16 MiB is refused with exit 3. No way
  back is needed for a real file: a concise DCF holds a few kilobytes.
- `heartbeat watch` ends with exit 1 when a supervised node timed out, also
  when its record was dropped, as docs/exitcodes.md says. A script that
  wants the old result reads `timeouts` of the summary instead.
- On 64-bit platforms, a `--count` of the watch commands and `monitor`, a
  `--max` of `lss fastscan`/`lss assign-all` or a `--slcan-baud` above
  2147483647 is refused with exit 3. Use 0 for no count limit where the
  flag allows it, or a value within the range.

### Fixed

- EDS, DCF and concise DCF files are read up to 16 MiB (16,777,216 bytes),
  go-canopen's own bound for EDS and DCF files, before they are parsed: a
  larger regular file is refused with exit 3 (`invalid_eds`, "file larger
  than 16777216 bytes") without being read, and a pipe or device is read up
  to the bound. Since v0.7.6 such EDS and DCF files were refused only after
  they had been read whole. For binary concise DCF files, which go-canopen
  does not bound, the 16 MiB bound is new. `cdcf show`, `cdcf apply` and
  `eds generate` read their file once instead of twice, so a named pipe
  works with them.
- `heartbeat watch` ends with exit 1 when a supervised node timed out, also
  when the output did not keep up and the timeout record was dropped, and
  when a node is lost at the end, as docs/exitcodes.md says. Before, a
  timeout dropped from the full queue of 1024 events was not counted and
  the watch ended with 0.
- Integer flags take their value within -2147483648..2147483647 on every
  platform and refuse anything beyond it with exit 3 (`invalid_input`,
  "out of range"), before the flag's own range applies. On 32-bit
  platforms (the linux/armv7 release) a larger value kept only its low 32
  bits and could pass that range check. On 64-bit platforms most such
  values were already refused by the flag's own range; the `--count` of
  `monitor`, `heartbeat watch`, `emcy watch`, `pdo watch` and `mpdo watch`
  the `--max` of `lss fastscan` and `lss assign-all`, and `--slcan-baud`
  accepted them and now refuse them (exit 3).
- `sdo dump` and `dcf export` refuse an empty `--eds ""` as a missing
  required flag: exit 2 with a usage error (an error document with
  `--format json`). Before, the command ended with a Go runtime error on
  stderr and no error document.
- Text and table output write the control characters (C0, DEL, C1, also as
  single Latin-1 bytes) and bidirectional controls of names and descriptions
  from EDS and DCF files and of interface names from traces escaped
  (`\x1b`, `\u202e`): `eds show`, `sdo read`/`sdo dump` with `--eds`,
  `pdo show`, `dcf apply`, `cdcf show`, `cdcf apply`, `monitor`, `decode`,
  `pdo watch`, `mpdo watch` and every table. JSON output is unchanged.

### Added

- `dropped` in the summary of `heartbeat watch`, `emcy watch`, `pdo watch`
  and `simulate` (additive JSON field; the record schema leaves the summary
  open): the events not written because the output did not keep up (queues
  of 1024 events, 256 state changes for `simulate`). In text output a line
  on stderr reports them.
- CI: the tests on linux/386 (job `test-386`), where `int` has 32 bits.
- `make fuzz` finds every `Fuzz` function with `go test -list` instead of a
  fixed list.

### Documentation

- SECURITY.md: a table of the bounds (file sizes, uploads, timeouts,
  retries, queues, productions, integer flags, MPDO lists, PDO mappings),
  the escaping of names in text output and a note that `slcan:tcp://` is
  plain, unauthenticated TCP.
- docs/exitcodes.md: `mpdo watch` among the streams, the exit 1 of
  `heartbeat watch`, the integer range, the empty `--eds`, and
  `invalid_eds` for files over 16 MiB. docs/json-output.md: `dropped`.
- ARCHITECTURE.md: the three inputs that are checked after the safety
  check (`mpdo scanner`/`dispatcher` entries after the split at commas, the
  `cia402 move` target and `velocity`, `simulate --tick`). TESTING.md:
  readiness, bounds, the 32-bit job and the fuzz discovery.

### Tests

- The command tests wait for the command to open its interface, or for
  `simulate`'s `ready` record, and step on the records it writes, instead of
  sleeping (`TestSimulateLSS` passes 30 runs with `-race -cpu 1`).
- Bounds: a sparse file of 16 MiB + 1 byte through every command that reads
  an EDS, DCF or concise DCF (exit 3, less than 4 MiB allocated), files of
  exactly 16 MiB, named pipes read once, `/dev/zero`.
- Dropped events in a `testing/synctest` bubble with a stalled stdout, the
  integer flags of the whole command tree, the empty `--eds`, and ESC, BEL
  and U+202E in an EDS, a DCF and a candump interface name.

---

## v0.7.7

**Date:** 2026-11-15
**Previous release:** v0.7.6

No command or flag is added or changed.

### Changed

- Built on go-canopen v0.6.2 (was v0.6.1), go-canbus v0.10.1 (was v0.10.0) and go-serial v0.4.1 (was v0.4.0) (go-canbus RELEASE.md, v0.10.1; go-serial RELEASE.md, v0.4.1). For the tool this means: a send that waits for another send ends when the command is stopped; on Windows a serial write to an SLCAN adapter that times out is reported as an error, and on Linux and macOS an adapter path that is not a character device is refused when it is opened.

---

## v0.7.6

**Date:** 2026-11-15
**Previous release:** v0.7.5

No command or flag is added or changed.

### Changed

- Built on go-canopen v0.6.1 (was v0.6.0) (go-canopen RELEASE.md, v0.6.1). For the tool this means:
  - An SDO transfer ends with a protocol error after more than four responses in a row that move it no further, and a USDO bulk download waits at most the response timeout between two segments; before, such a transfer went on until the command was stopped.
  - An EDS or DCF file larger than 16 MiB, or one that declares more than 65,536 sub-objects, is refused.
  - A NaN is refused as the limit of a float object, and a value beyond the range of REAL32 is refused instead of written as an infinity.
  - The commands that boot or scan a network and are stopped while they run report that the client is closed.

---

## v0.7.5

**Date:** 2026-11-14
**Previous release:** v0.7.4

### Summary

Dependency update; no change to canopenctl's own code. (v0.7.4 was
published from the same commit as v0.7.3 and has no changes of its own.)

### Dependencies

- go-canopen v0.6.0 (from v0.5.3). What reaches the commands:
  - `eds show`, `sdo` (with `--eds`) and `simulate --eds`: the string and
    domain values that a `CompactSubObj` array copies into its elements
    are bounded to 1 MiB per file; these commands build leniently, so
    the remaining elements of an object over the bound are skipped with a
    warning.
  - `simulate`: a NaN written to a REAL32 or REAL64 object with a
    `LowLimit` or `HighLimit` is refused with abort 0609 0030h (invalid
    value); objects without limits accept NaN as before.
  - `sdo read --block`: an upload without a size indication above
    `--max-size` is aborted with "out of memory" (0504 0005h), as a
    segmented one is; before, up to 7 bytes more were accepted. The
    `simulate` SDO server does the same for block downloads above its
    size limit.
  - `lss fastscan`, `lss assign-all` and `boot --lss`: a Fastscan listing
    ends with the `lss_conflict` error (exit 12) when more than 127 values
    of one address part answer, even if no address completes.
  - `boot`: malformed 0x1000, 0x1F56:01 or 0x1020:01 values of a slave
    fail its boot (`boot_failed`); a malformed configuration date counts
    as not up to date, so the slave is configured again. A network boot-up
    replaced by a newer one ends at once.
  - `--fd` (USDO): a segmented transfer times out when the server only
    repeats its previous segment or confirmation.
  - `eds generate`: Unicode format characters (such as U+202E and
    U+FEFF) are removed from object names in the generated comments.
- `version` reports go-canopen 0.6.0.

---

## v0.7.3

**Date:** 2026-11-14
**Previous release:** v0.7.2

### Summary

Dependency update; no change to canopenctl's own code.

### Dependencies

- go-canopen v0.5.3 (from v0.5.1): SDO clients ignore an abort for another
  object while they wait for an initiate response, so a repeated or late
  frame of an earlier transfer no longer fails the next `sdo` command on a
  bus that repeats or delays frames.
- go-canbus v0.10.0 (from v0.9.1): `-i slcan:` over TCP: sends honour
  their timeout during the write, and closing never waits on an adapter
  that stopped reading; ISO-TP and database handling in go-canbus are
  bounded (not used by canopenctl's commands).
- `version` reports go-canopen 0.5.3 and go-canbus 0.10.0.

---

## v0.7.2

**Date:** 2026-11-13
**Previous release:** v0.7.1

### Summary

Interop pin update; no change to canopenctl's own code.

### Interoperability

- The interop suite pins the canopen-interop v0.4.0 images by release and
  digest (was v0.3.1), the same as go-canopen v0.5.1. Contract 1.2 adds
  only the optional `upstream` block of the capability document; the
  three reference images and their operations are unchanged.
- CI Interop workflow, amd64 and arm64: 220 scenarios each, 152 passed,
  5 known differences, 63 skipped, 0 failed, per adapter the same as with
  v0.3.1.

### Documentation

TESTING.md, LIMITATIONS.md.

---

## v0.7.1

**Date:** 2026-11-13
**Previous release:** v0.7.0

### Summary

Dependency update; no change to canopenctl's own code.

### Dependencies

- go-canopen v0.5.1 (from v0.5.0): no code change; its interop suite now
  pins canopen-interop v0.4.0 (contract 1.2), with the same results.
- go-canbus v0.9.1 (from v0.9.0) and go-serial v0.3.0 (from v0.2.1).
  canopenctl only reads traces and talks SocketCAN or the virtual bus;
  go-serial's stricter parameter checks do not change its behaviour.

---

## v0.7.0

**Date:** 2026-11-08
**Previous release:** v0.6.1

### Summary

go-canopen v0.5.0 and go-canbus v0.9.0. go-canopen is now tested against
recorded traffic of real Copley Controls drives; two of the decoder fixes
it brought show in `monitor` and `decode`.

### Fixed

- `monitor`, `decode`: a node guarding answer with the toggle bit clear
  (`701#05` after `701#R`) was shown as a heartbeat; it is now a
  `guard-response`, as the answers with the toggle bit set already were
  (go-canopen's `dissect.Tracker`). **JSON**: such frames change `kind`
  from `heartbeat` to `guard-response`; `--service heartbeat` shows both
  as before.

### Added

- `monitor`, `decode`: PDOs on COB-IDs set or read over SDO earlier in the
  trace are decoded as that node's PDO, with `"configured": true` in the
  `pdo` object (record schema updated). A recorded Copley drive sends its
  TPDO5 on 0x180, which was `unknown`.

### Dependencies

- go-canopen v0.5.0 (from v0.4.1), go-canbus v0.9.0 (from v0.8.0). canopenctl
  only reads traces; go-canbus's writer and ISO-TP fixes do not change its
  behaviour.

### Tests

- `decode` of frames recorded from a Copley drive (go-canopen's
  testdata/captures): both guard answers, the learned TPDO5.

---

## v0.6.1

**Date:** 2026-11-08
**Previous release:** v0.6.0

### Changed

- Release binaries are built with the latest Go 1.26 patch release; v0.6.0 was built with go1.26.0.

---

## v0.6.0

**Date:** 2026-11-07
**Previous release:** v0.5.0

### Breaking

- `version` prints one line, the same in every OT Fabric CLI (was four
  lines):
  `canopenctl 0.6.0 (tag v0.6.0, commit <sha>, built <date>, go-canbus 0.8.0, go-canopen 0.4.1, go-serial 0.2.1, go1.26.x, linux/amd64)`.
  The version has no leading `v`; the OT Fabric libraries follow the build
  date. A development build (`go build`, or `make build` off a tag) prints
  `canopenctl dev (commit <sha>[-dirty], built ..., ...)`; `go install
  ...@vX.Y.Z` reports that version.
- `version --format json` (and `CANOPENCTL_FORMAT=json`) writes one compact
  line without the `schemaVersion` envelope, every key always present:
  `{"name","version","tag","commit","built","libraries":[{"name","version"}],"go","platform"}`.
  `goCanopen`, `goCanbus` and `buildDate` are replaced by `libraries` and
  `built`; `version` left `schemas/result-v1.schema.json`. Upgrade: read
  `.libraries[] | select(.name == "go-canopen") | .version` instead of
  `.result.goCanopen`.

### Added

- `version --json`.
- Shell completion of values for bash, zsh, fish and PowerShell: every flag
  with a fixed set completes it (`--format`, `--slcan-bitrate`, `sdo
  --type`, `--service`, `eds convert --to`, `store`/`restore --group`, `lss
  configure --bit-rate`/`--node-id`, `mpdo configure --mode`), `--eds` and
  EDS/DCF/concise DCF arguments complete files of their type, `nmt`, `lss
  switch` and `program control` complete their sub-commands, and free values
  (node-IDs, indices, durations) no longer offer file names.

### Fixed

- `make build` injects the full commit SHA (was the short one), and the
  version and tag only on a commit that is exactly a tag (otherwise the
  binary reports `dev`, not a `git describe` string).

---

## v0.5.0

**Date:** 2026-11-07
**Previous release:** v0.4.0

### Breaking

- A safety refusal exits 13 (was 9): a state-changing command on an
  interface that is not virtual without `--yes`. Exit 9 now means only a
  missing privilege to open the interface (`permission`), as in the
  organisation's exit-code table. Scripts that test for 9 to detect a
  missing `--yes` must test for 13; the JSON error is unchanged
  (`"kind": "safety"`, `"code": "confirmation_required"`).

---

## v0.4.0

**Date:** 2026-11-04
**Previous release:** v0.3.2

SAST review (gosec and opengrep at severity and confidence low): 34
findings, all fixed in code, none accepted. Four were real defects where an
integer flag wrapped before its range check. Hostile-peer, chaos and fuzz
tests added; the chaos test found a go-canopen SDO defect (wrong data after
a retry), fixed in go-canopen v0.4.1.

### Breaking

- Go 1.26 or later is required to build (`go fix` applied).
- Files canopenctl writes (`sdo read --output`, `eds convert`,
  `eds generate`, `dcf export`, `cdcf convert` with `--output`) are created
  with mode 0600 (was 0644), and the directory `eds generate` creates with
  0750 (was 0755). Existing files keep their mode.
- `--baud` of `eds convert` refuses 1..9: the help said 10..1000 and they
  were accepted.
- Uploads (`sdo read`, `pdo`, `program status`, USDO with `--fd`) larger
  than 1 MiB fail unless `--max-size` is raised: go-canopen v0.4.0 bounds
  USDO uploads as it already bounded SDO uploads.

### Fixed

- Integer node-ID flags were converted before their range check, so 257
  became node-ID 1 (and 258 node-ID 2) and passed: `--client-id` (`--fd`
  commands), `boot --master-id`, `lss assign-all --first` and
  `simulate --node-id`. They are refused with exit 3.
- A go-canopen SDO transfer retried with `--retries` on a bus that delays
  or reorders frames could report wrong data of the right length
  (go-canopen v0.4.1).

### Added

- `--max-size` on the SDO/USDO commands: the largest upload accepted
  (1 B..1 GiB, default 1 MiB); a larger one is aborted with 0x05040005
  before it is held, exit 6, and the message names `--max-size`.
- `--retries` also repeats an SDO transfer that broke on a lost,
  duplicated or reordered frame (abort 0x05030000 toggle, 0x05040001
  command, 0x05040002..04 block size, sequence, CRC), after waiting one
  `--timeout` for frames of the broken transfer. It repeated only
  timeouts; those aborts ended about half the transfers on a faulty bus.
- Tests: hostile SDO servers (4 GiB announced, endless segments),
  `TestMonkeySDO` (SDO through a dropping, duplicating, delaying,
  reordering bus), fuzz targets `FuzzParseNumbers`, `FuzzDecodeTrace`
  and `FuzzEDSFile`, and regression tests for every finding.

### Changed

- Built on go-canopen v0.4.1, go-canbus v0.8.0 (Go 1.26 floors match).
- Interop images canopen-interop v0.3.1 (contract 1.1 unchanged); shared
  workflows v3.3.1; CI on Go 1.26 and 1.27.

---

## v0.3.2

**Date:** 2026-10-31
**Previous release:** v0.3.1

### Changed

- Policy 1.2: build output in `bin/` and `release/`, a per-package coverage floor, and more tests and CI. No change in behaviour.
- Built on go-canbus v0.7.2, go-canopen v0.3.3, go-serial v0.2.1.

---

## v0.3.1

**Date:** 2026-10-31
**Previous release:** v0.3.0

### Dependencies

- go-canopen v0.3.2: program download, scan and LSS node-ID assignment fixes (see its release notes), and go-canbus v0.7.1. No command changes.

---

## v0.3.0

**Date:** 2026-10-30
**Previous release:** v0.2.1

Exit codes converge on the organisation table (ADR-0006). **Scripts that test for these codes must change.**

| Case | Old | New |
|---|---|---|
| Missing privilege (`permission`) | 7 | 9 |
| Interrupted before a result (`code` `canceled`) | 10 (`internal`) | 130 (`interrupted`) |

All other codes are unchanged, 11 (`abort`) and 12 (`device`) included. `error-v1.schema.json` adds the kind `interrupted`. Exit 7 is now reserved for a partial result, which canopenctl does not produce today.

`CANOPENCTL_OUTPUT_FORMAT` is now accepted besides `CANOPENCTL_FORMAT`, which is the canonical name and wins when both are set.

---

## v0.2.1

**Date:** 2026-10-30
**Previous release:** v0.2.0

Built on go-canopen v0.3.1 (was v0.3.0).

- **`boot`**: go-canopen v0.3.1 fixes a race of the network boot-up. A
  slave whose boot-up arrived before the manager's NMT reset communication
  was already being configured when the reset undid its configuration, and
  `boot` reported it failed (status K); the boot-up now cancels the running
  boot slave processes before the reset.
- **Interop scenarios for the v0.2.0 commands** against canopen-interop
  v0.2.0 (contract 1.1, images pinned by digest):
  - `lss` against CANopenNode's and Lely's LSS slaves: identify, select,
    inquire, bit timing, configure node-ID, store, Fastscan of unconfigured
    and configured devices, assign-all; and the LSS masters of all three
    stacks against `simulate --lss` (inquire, configure node-ID, store kept
    across a restart with `--store`, Fastscan, assign-all).
  - `mpdo configure`, `dispatcher`, `scanner` on Lely devices, checked
    with Lely's DAM- and SAM-MPDOs and by SDO; `mpdo watch` of Lely's MPDOs.
  - `boot` of every stack's device (concise DCF, identity, start), with the
    other product's identity (error status M, exit 1), with `--lss` for the
    stacks' LSS slaves, and of a network with a device of every stack;
    Lely's boot master booting `simulate`.
  - `cdcf convert` byte for byte against Lely's dcfgen and dictionary dump;
    `cdcf apply` to every stack's device, read back.
  - `store`/`restore`, `program` and `--fd`: recorded skips — no device of
    the contract has 0x1010/0x1011 or 0x1F50/0x1F51 (probed: abort
    0x06020000), no stack implements CANopen FD.
- Four new known differences, observed on the bus: CANopenNode v4.1's LSS
  slave answers neither identify service; Lely's LSS slave applies a
  configured node-ID only at NMT reset communication and answers Fastscan
  also when configured. LIMITATIONS.md says how to work with them.

Verification:

- Interop on Linux 7.0 arm64 (vcan0), full suite twice with identical
  results, the new scenarios three more times: 152 pass, 5 known
  differences, 63 skips, 0 failures (before: 93 pass, 1 known, 17 skips).
  Per adapter: canopennode 48/2/23, lely 62/3/8, pythoncanopen 41/0/32,
  mixed network 1 pass.
- `make check` (fmt, staticcheck, golangci-lint, vet, cross, govulncheck,
  tests with the race detector, coverage 93.0 %); golangci-lint and go vet
  with the interop build tag.

---

## v0.2.0

**Date:** 2026-10-29
**Previous release:** v0.1.1

Built on go-canopen v0.3.0 (was v0.2.0): LSS, MPDO, CiA 302 network
management and CANopen FD.

- **`lss`**: an LSS master (CiA 305). `switch` (global), `select`
  (selective, by LSS address), `inquire` (address and node-ID),
  `configure` (node-ID, bit rate from the CiA 301 table, store), `activate`
  (bit timing switch), `identify` (non-configured devices, or an address
  range), `fastscan` (the addresses of every unconfigured device) and
  `assign-all` (a node-ID for each, with `--avoid` and `--store`). A
  refusal is exit 12 (`lss_refused`), no answer exit 5 (`no_response`).
- **`mpdo`**: `configure` makes a TPDO or RPDO an MPDO in source or
  destination address mode, `scanner` and `dispatcher` write the object
  scanner and dispatcher lists, `watch` decodes MPDOs (passive).
- **`boot`**: the CiA 302-2 network boot-up as a manager — slaves with their
  DCF or concise DCF, expected identities, mandatory and optional slaves,
  `--lss` for the LSS step that gives unconfigured devices the node-ID of
  the slave whose identity they have, `--store`, `--no-start`. The result
  lists each slave's CiA 302 boot status; a failed slave is exit 1.
- **`cdcf convert`, `show`, `apply`**: concise DCFs (0x1F22) from DCFs
  (PDOs in the CiA 301 sequence), listed, and written entry by entry.
- **`store`** and **`restore`** (0x1010/0x1011, `--group`, `restore
  --reset`); **`program download`** (CiA 302-3: stop, clear, image, flash
  status, identification, start), **`program control`** and **`program
  status`**.
- **CANopen FD**: `--fd` (and `--brs`) on `sdo read/write/dump` (USDO
  client, `--block` for bulk downloads, `--client-id`), `scan`, `nmt`,
  `heartbeat watch`, `emcy watch` (20-byte FD emergencies), `sync`, `pdo
  show/map`, `dcf apply` and the new commands. `monitor --fd` and `decode`
  now decode CAN FD frames: USDO requests and responses (`--service usdo`)
  and FD emergencies; before, they skipped CAN FD frames. A USDO abort is
  exit 11 with its SDO equivalent and `usdoCode`.
- **`simulate`**: `--lss` (an LSS slave; without `--node-id` it starts
  unconfigured), `--serial`, `--fd`, `--store FILE` (store and restore,
  LSS store) and `--program` (program download objects with an in-memory
  program).
- JSON: new result and record shapes in the schemas (additions only,
  `schemaVersion` 1.0); new error codes `lss_refused`, `lss_conflict`,
  `no_node_id`, `program_failed`, `boot_failed`, `mpdo_inactive`.

Verification:

- In-process tests of every new command against go-canopen nodes on the
  virtual bus with the race detector: LSS slaves (unconfigured and
  configured, with and without a store), MPDO producer and consumer,
  store/restore and program download devices, the CiA 302 boot-up with
  and without the LSS step, CANopen FD nodes over USDO; JSON output
  validated against the schemas; whole-module coverage ≥ 90 %.
- End to end on vcan0 (Linux 7.0, CAN FD MTU): two unconfigured
  `simulate --lss` processes found by `lss fastscan` and booted by `boot
  --lss`; a `simulate --fd` process operated over USDO (`sdo read`, `nmt
  --wait`, `program download`, `scan`) while `monitor --fd` decoded the
  USDO traffic.
- Interop: the existing suite against CANopenNode, Lely CANopen and
  python canopen passes on the canopen-interop v0.2.0 images (pinned by
  digest; contract 1.1 only adds things) in CI on amd64 and arm64. The
  new commands have no interop scenarios yet.

---

## v0.1.1

**Date:** 2026-10-29
**Previous release:** v0.1.0

Built on go-canopen v0.2.0 (was v0.1.0).

- `sdo read` and `sdo write` with `--block` now handle empty values. A block
  transfer of 0 bytes may end without a data segment: Lely's SDO server sends
  such an upload, python canopen's client such a download. go-canopen v0.1.0
  read that end message as an out-of-order segment and timed out; v0.2.0
  accepts it.
- The interop suite pins the canopen-interop v0.1.0 images by digest.

---

## v0.1.0

**Date:** 2026-10-29
**Previous release:** none

## Summary

First release of canopenctl, a command-line toolkit for CANopen networks
built on go-canopen and go-canbus v0.7.0: monitor and decode traffic, SDO,
NMT, heartbeat, EMCY, SYNC, TIME, PDOs, EDS/DCF files, CiA 402 drives and
simulated nodes, on SocketCAN, serial-line CAN adapters and an in-process
virtual bus.

## Additions

- **`monitor`** decodes live traffic as CANopen messages (NMT, SYNC, TIME,
  EMCY with the meaning of its code, PDOs, SDO with segmented and block
  transfers attributed to their object, heartbeat, boot-up, node guarding,
  LSS), filtered by `--node` and `--service`; **`decode`** does the same for
  trace files (candump, JSON Lines, pcap, pcapng, ASC, BLF, TRC).
- **`sdo read`, `sdo write`, `sdo dump`**: expedited, segmented and block
  transfer, data types from `--type` or `--eds`, files for DOMAIN objects,
  `--verify`; an abort code is reported with its meaning and as exit code
  11 (JSON: the error's `abort` object).
- **`nmt`** to one node or all, with `--wait` for the heartbeat or boot-up
  that confirms it; **`heartbeat watch`** (boot-ups, state changes,
  timeouts); **`scan`** (device type, profile and identity of nodes 1..127).
- **`emcy watch`**, **`sync`** (period, count, counter) and **`time`**.
- **`pdo show`**, **`pdo map`** (CiA 301 configuration sequence, checked
  against `--eds`) and **`pdo watch`** (decoded values; passive with
  `--cob-id`/`--map`).
- **`eds validate`**, **`eds show`**, **`eds convert`** (EDS ↔ DCF with the
  node-ID), **`eds generate`** (typed Go code), **`dcf apply`** (with
  `--dry-run`) and **`dcf export`** (a node's values into a DCF).
- **`cia402 state`, `enable`, `disable`, `fault-reset`, `quick-stop`,
  `mode`, `move`, `velocity`**: a drive operated through its statusword,
  each step verified; a drive fault is exit 12 with the drive's state.
- **`simulate`**: a complete go-canopen node from an EDS or DCF (or a
  built-in device), optionally a CiA 402 drive, with ticking objects and an
  emergency on request, for demos and tests.
- **Safety**: every state-changing command needs `--yes` on an interface
  that is not virtual; passive commands open slcan adapters listen-only;
  productions are bounded.
- `--format text|table|json` with JSON Schemas (`schemas/`), JSON Lines
  streams, stable exit codes (`docs/exitcodes.md`).

## Verification

- In-process tests of every command against go-canopen nodes (CiA 401 I/O
  module, built-in device, CiA 402 drive) on the virtual bus, with the race
  detector; golden JSON validated against the schemas; ≥ 90 % coverage.
- End to end on vcan0 (Linux 7.0): simulated node and drive processes
  operated by canopenctl processes.
- Interop on vcan0 against CANopenNode v4.1, Lely CANopen 2.3.5 and python
  canopen 2.4.1 (canopen-interop): canopenctl against their devices, their
  clients against `canopenctl simulate`, their EDS checkers against
  `eds validate`.

---
