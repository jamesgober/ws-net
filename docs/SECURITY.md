# ws-net - Security

The threat model, every defense with the test that proves it and what it
costs, what ws-net does not defend, and the fuzzing and conformance
record.

<sub>Copyright &copy; 2026 <strong>James Gober</strong>.</sub>

## Threat model

The peer is hostile in both roles. For a server, the peer is any Internet
client, including a browser running an attacker's page with the victim's
cookies. For a client, the peer is a server that may be compromised or
impersonated (TLS authenticity is tls-net's job, not this crate's). The
caller (the application) is trusted to pass correct arguments: wrong
arguments are refused (`WsError::InvalidArgument`, `InvalidState`), never
undefined behavior. At risk: CPU, memory, the application's session
authority, intermediaries (proxy caches), and secrets inside messages.

The crate forbids `unsafe` code (`#![forbid(unsafe_code)]`), has no
third-party runtime dependency (parse-net, mod-rand, and for `deflate`
compress-lib are first party with no dependencies of their own), and has no reachable panic: `unwrap`,
`expect`, `panic!`, and `unreachable!` are denied by the lint wall, peer
input is read with `get` and checked slicing, the remaining fixed-size
indexing (SHA-1, base64, frame headers) was checked by hand to stay in
bounds, and the fuzz targets check all of it.

## Threats, defenses, tests

Every test named `test_attack_*` is in `tests/attacks.rs`.

| Id | Threat | Defense | Test | Cost |
|---|---|---|---|---|
| T-1 | Cross-site WebSocket hijacking: another site's page opens a socket with the user's cookies (CWE-1385) | The Tier 1 path (`accept`, `Acceptor`, `blocking::accept`) applies the same-origin rule; `OriginPolicy::allow` compares parsed origins, never substrings; `null` and non-web schemes never match; two `Origin` fields are refused | `test_attack_cswsh_*`, a property against a reference comparison, the `origin_policy` fuzz target | one origin parse per handshake |
| T-2 | DNS rebinding: the attacker's name resolves to the server | `AcceptPolicy::with_hosts`; same-origin ties the Origin to `Host` | `test_attack_dns_rebinding_foreign_host_refused_403` | one host parse per entry |
| T-3 | Request smuggling through a body on the upgrade request | `Transfer-Encoding` and any `Content-Length` but a lone `0` refused (`UnexpectedBody`) | `test_attack_smuggled_body_*` | two comparisons per field |
| T-4 | Slow-head CPU amplification (the class of CVE-2023-43669) | `HeadReader` and `Acceptor` resume where they stopped: linear total work | `test_attack_slow_head_*`; a unit test counts each byte examined once | none |
| T-5 | Handshake header floods | 16 KiB head, 64 subprotocols, 16 extension offers of 16 parameters | `test_attack_header_flood_refused` | constant |
| T-6 | Proxy cache poisoning by unmasked client data | a server fails on any unmasked frame (1002), no opt-out | `test_attack_unmasked_client_frame_fails_1002`, Autobahn | one branch |
| T-7 | Predictable masking keys | keys from the OS cryptographic source in 1 KiB batches (`Connection::client`); each key is zeroed once used; no key material in `Debug` | `test_attack_masking_keys_unpredictable_across_connections` | about 1.4 ns per key |
| T-8 | Masked frames from a server | a client fails (1002) | `test_attack_masked_server_frame_fails_1002` | one branch |
| T-9, T-10 | Oversized frames; a header claiming a terabyte | frame and message budgets from the header, before any payload (1009); reassembly grows only as payload arrives (at most eight times what arrived, or the input buffer), never by the claimed length; a message buffer never grows past its budget | `test_attack_length_lie_fails_before_payload_1009`, the budget property, `test_header_alone_reserves_nothing` | two comparisons per frame |
| T-11 | 64-bit length with the high bit set; overflow | refused (1002); saturating arithmetic on every peer-derived value; 32-bit build in CI | `test_attack_length_high_bit_fails_1002`, the i686 job | none |
| T-12 | Frame floods (millions of empty frames) | work linear in bytes, no memory per frame; counters for rate limits; the message timeout | `test_attack_frame_flood_*`, `flood/empty_continuations` | 10 to 18 ns per frame on hosted runners |
| T-13 | Ping floods without reading | an unwritten automatic Pong is replaced by the next; `pings_in` counter | `test_attack_ping_flood_output_bounded_one_pong` | none |
| T-14 | Unsolicited Pong floods | Pongs produce events, never output | `test_attack_pong_flood_output_stays_empty` | none |
| T-15 | Slow messages holding a budget | the message timeout (1008), 60 s by default (`Keepalive::with_message_timeout`) | `test_attack_slow_message_idle_and_close_hang_time_out`, `test_stalled_message_times_out_by_default` | 4 to 9 ns per tick |
| T-16 | Idle connections | `with_idle_timeout` (1001); `release_memory` frees all heap | the same test; `test_attack_many_idle_connections_hold_no_heap` | 0 heap when idle |
| T-17 | Slow consumers | `Limits::with_max_output` refuses a send past the budget (`OutputFull`); 262 bytes kept for Pong and Close | `test_attack_slow_consumer_refused_at_budget_close_still_fits`, a property under random sends | one comparison per send (about 2.4 ns, `docs/PERFORMANCE.md`) |
| T-18 | Memory per connection across many connections | inline size at most 512 bytes; idle heap 0 after `release_memory`; every buffer budgeted | `test_attack_many_idle_connections_hold_no_heap`, `tests/memory.rs`, the soak | none |
| T-19 | Decompression bomb: a small compressed message that inflates to gigabytes (the class of CVE-2026-1526 and CVE-2026-15709) | feature `deflate` only: inflation writes into the reassembly buffer with its output capped at `max_message` while it runs (1009), never checked after; the compressed size of a message is capped too (`max_message` plus a sixty-fourth plus 1 KiB) | `test_bomb_stops_at_the_budget` (16 MiB of zeros against a 1 MiB budget, memory checked on every poll), `test_inflated_size_budget_exact_and_one_over`, `prop_inflate_within_budget`, the `deflate_message` fuzz target, `test_inflate_fed_byte_by_byte_is_linear` | one comparison per output chunk; inflation costs O(input + output) per call since compress-lib 0.7 (4 MiB fed one byte per poll in under 3 s in a debug build; 0.6.0 was quadratic, D-062) |
| T-20 | Compression side channels (CRIME, BREACH style: attacker-chosen data compressed with a secret leaks it through sizes) | `deflate` is not a default feature; a server declines unless its policy has `with_deflate`; no context takeover by default in either direction, so one message cannot probe another; `SendOptions::uncompressed()` per message; nothing under 256 bytes compressed by default | `test_send_options_and_min_size`, `test_no_takeover_back_reference_into_previous_message_fails` | the compression ratio of takeover |
| T-21 | Compression memory across many connections | engines built on first use; no window kept without takeover; `release_memory` drops engines that hold no context; window bits capped by configuration; `memory_in_use` counts them | `test_memory_released_and_wiped` | `wipe` zeroes both engines' windows (compress-lib's `wipe`) before dropping them; about 12 KiB per decompressor and 330 KiB per level-1 compressor at 15 bits while in use (compress-lib's figures) |
| T-22 | Invalid UTF-8 passed downstream | validated once per byte, failing at the first bad byte (1007), across fragments and reads; compressed text as it is inflated, at fixed points (every KiB of compressed input and each frame's end) so the result does not depend on how the input was split | `test_attack_invalid_utf8_fails_1007`, Autobahn section 6, the UTF-8 property, `test_compressed_text_bad_byte_fails_in_first_fragment` | linear |
| T-23 | Log injection through close reasons | the reason is delivered verbatim and documented as peer text | `test_attack_close_reason_control_characters_delivered_verbatim` | none |
| T-24 | Close-handshake hangs | `with_close_timeout` (5 s default); `should_close_transport` | the timeout test | 4 to 9 ns per tick |
| T-25 | Panics as denial of service | no panic by construction; fuzzing with small, default, and lifted budgets | `test_attack_extreme_arguments_never_panic`, all fuzz targets | none |
| T-26 | A revoked session keeps its socket | `close(POLICY_VIOLATION, ..)` at any time, even mid-message; `wipe()`; every buffer that held message bytes was zeroed before it was freed or regrown, so `wipe()` leaves no earlier copy | `test_attack_revoked_session_close_1008_mid_message_then_input_ignored`, `test_freed_buffers_hold_no_message_bytes` | none |
| T-27 | Cross-protocol bytes after the upgrade | strict frame rules fail at the first bad byte (1002) | `test_attack_http_bytes_after_upgrade_fail_1002` | none |
| T-28 | Allocator exhaustion aborting the process | `try_reserve_exact` on reassembly growth: `AllocationFailed` (1011) | `tests/memory.rs` scenario 7 with a failing allocator; `test_attack_allocation_failure_closes_1011` | one branch per growth |
| T-29 | Information leaks through `Debug`, `Display`, or errors | no key or seed in either; errors, `Connection`, `ServerHandshake`, `ClientHandshake`, and `PreparedMessage` print no payload, query, or header value. The payload containers `Event`, `Message`, and `CloseFrame` print their payload, as their `Debug` exists to do: do not log them where the data is secret | `test_attack_debug_and_display_leak_no_payload` | none |
| T-30 | Message-content attacks (JSON bombs) | out of scope (the application); ws-net bounds the size | n/a | n/a |

Memory is bounded by configuration, never by input (NFR-5), and
`tests/budget_audit.rs` keeps it so: every heap growth site in `src/` carries
a `// budget:` note naming its guard. The peer reaches the ones guarded by
`max_message` (reassembly), `max_output` and its 262-byte headroom (the
automatic Pong and Close), `input_buffer`, and the 16 KiB head limit. The
rest are fixed sizes, or sized by the caller's own arguments. A new site
without a note fails CI.

## What ws-net does not defend

Authentication and authorization, cross-connection rate limiting, message
schema validation, TLS, and amplification through application broadcasts
belong to other layers (gate-net, bouncer-io and rate-net, the
application, tls-net). `wipe()` zeroes buffers through
`core::hint::black_box`, which Rust documents as best effort: it is a
strong hint against removing the writes, not a guarantee. A guaranteed
wipe needs volatile writes, which need `unsafe`. Secrets that need a
guarantee belong in a key vault, not in WebSocket buffers. Buffers are
zeroed before they are freed or regrown, with one exception: a piece of
compressed input that inflates to more than four times its size makes
compress-lib grow the message buffer itself, which frees the old one as
it is.

## Conformance

The Autobahn TestSuite (`crossbario/autobahn-testsuite:25.10.1`) runs in CI
on every change, in both roles, with a strict check (`autobahn/check.py`:
every case OK in behavior and close behavior; NON-STRICT counts as a
failure). From 0.5.0 to 0.8.0, sections 1 to 10: 301 cases, 0 failures as a
server and as a client. From 0.9, with the `deflate` feature, sections 1 to
13 (12 and 13 are permessage-deflate): 517 cases, 0 failures in both roles.
Cases 7.1.6, 7.13.1, and 7.13.2 are informational by the suite's own
design.

## Fuzzing

Eleven cargo-fuzz targets (`fuzz/`), the corpus outside the repository:

| Target | Input | Oracle |
|---|---|---|
| `frame_header` | arbitrary bytes | no panic; every accepted header re-encodes to the same bytes; every prefix asks for more |
| `connection_server`, `connection_client` | bytes, budgets small, default, or lifted | no panic; split invariance; output is whole valid frames; memory within the configured bound |
| `connection_api` | a sequence of calls, input, and clock ticks | a refused call changes neither state nor output; state only moves forward; output within budget plus headroom |
| `server_head` | head bytes, cut points | `HeadReader` equals `from_head`; an accepted head answers a 101 |
| `client_head` | response bytes | the one-shot and resumable readers agree; an accepted response names an offered protocol |
| `extension_parse` | `Sec-WebSocket-Extensions` values | token names and values; caps hold |
| `origin_policy` | allowlist entry, Origin, Host | an identical origin is permitted; nothing but http or https is |
| `handshake_key` | `Sec-WebSocket-Key` values | accepted exactly when canonical base64 of 16 bytes |
| `differential_tungstenite` | client bytes | what ws-net and tungstenite 0.30.0 deliver agrees as far as both go |
| `deflate_message` | bytes to a server that negotiated permessage-deflate, window and takeover from the input | no panic; split invariance; whole output frames; memory within the bounds |

Run: `fuzz/run-all.sh 24` (WSL or Linux, nightly). The record of each run
is below; every crash becomes a regression test before it is fixed.

### 0.7.0: 2026-11-04 to 2026-11-05

All ten targets, 24 hours each, at once on one shared machine (WSL,
nightly, one libFuzzer process per target), on the code after the
fixes below. No crash, no timeout, no out-of-memory, no artifact.
35.32 billion inputs in all.

| Target | Inputs run | Findings |
|---|---:|---|
| `frame_header` | 12.29 billion | none |
| `extension_parse` | 7.27 billion | none |
| `handshake_key` | 5.59 billion | none |
| `origin_policy` | 4.53 billion | none |
| `server_head` | 2.38 billion | none |
| `client_head` | 1.82 billion | none |
| `connection_client` | 486 million | none |
| `connection_api` | 446 million | none |
| `connection_server` | 245 million | none |
| `differential_tungstenite` | 245 million | none |

### 0.9.0: 2026-11-06 to 2026-11-07

The 72-hour runs (NFR-14), on the 0.9 code, were cut short together at
2026-11-07T19:56Z when the shared host restarted WSL; libFuzzer reports
the interruption, not a finding. The ten targets ran 32 hours 6 minutes,
`deflate_message` 24 hours 50 minutes (on compress-lib 0.7), so each
passed the 24-hour bar again. No crash, no out-of-memory, no leak. 58
reported timeouts were WSL clock steps: each input replayed and passed.
The 14 inputs kept as slow replay in about a second each. 14.55 billion
inputs in all. Both runs restarted on 2026-11-08 from the corpora they
grew, for the full 72 hours before 1.0.

| Target | Inputs run | Findings |
|---|---:|---|
| `frame_header` | 4.91 billion | none |
| `extension_parse` | 2.42 billion | none |
| `handshake_key` | 2.12 billion | none |
| `origin_policy` | 1.96 billion | none |
| `server_head` | 1.33 billion | none |
| `client_head` | 845 million | none |
| `connection_api` | 265 million | none |
| `connection_server` | 257 million | none |
| `connection_client` | 194 million | none |
| `differential_tungstenite` | 137 million | none |
| `deflate_message` | 118 million | none |

### 0.10.0: 2026-11-12 to 2026-11-16

The full 72 hours (NFR-14) on every target, on the final 0.10.0 code.
`deflate_message` ran on compress-lib 1.1.0, the version a 0.10.0 build
resolves to, from 2026-11-13 to 2026-11-16; the other ten from 2026-11-12
to 2026-11-15. No crash, no timeout, no out-of-memory, no leak, no
artifact. One WSL clock step on `frame_header` was replayed and passed.
170.70 billion inputs in all.

| Target | Inputs run | Findings |
|---|---:|---|
| `frame_header` | 60.44 billion | none |
| `extension_parse` | 27.59 billion | none |
| `handshake_key` | 26.09 billion | none |
| `origin_policy` | 22.27 billion | none |
| `server_head` | 15.19 billion | none |
| `client_head` | 7.74 billion | none |
| `connection_server` | 3.70 billion | none |
| `deflate_message` | 2.47 billion | none |
| `differential_tungstenite` | 1.85 billion | none |
| `connection_api` | 1.69 billion | none |
| `connection_client` | 1.68 billion | none |

### 0.10.1: 2026-12-07 to 2026-12-08

24 hours on the four targets that feed input, which check `feed_all`
whole and in pieces against `feed`. The other seven do not touch the
input buffer and are unchanged since their 72-hour run for 0.10.0. The
run started from empty corpora. No crash, no timeout, no out-of-memory,
no leak, no artifact. 2.14 billion inputs in all.

| Target | Inputs run | Findings |
|---|---:|---|
| `connection_api` | 1.04 billion | none |
| `connection_client` | 451 million | none |
| `connection_server` | 396 million | none |
| `deflate_message` | 252 million | none |

## Defects fixed

Before 0.7.0 the engine and the handshake were checked again against
this threat model. Twelve defects turned up, none reachable for code
execution or a crash (the crate forbids `unsafe`), all fixed in 0.7.0
with a regression test each (`tests/regressions.rs`):

| Area | Defect | Effect before the fix |
|---|---|---|
| close | a failed connection with output unwritten had no timer left | a peer that never read held the transport open |
| close | a client's masked Pong and Close (131 bytes each) did not both fit the 256-byte headroom | a flooded client could answer but not close |
| keepalive | a Ping refused by full output left its deadline in the past | a timer loop woke on every tick |
| frames | a failed UTF-8 message was still marked as lent | `detach_message` returned invalid bytes as Text |
| frames | a send that failed part way (key refill) left frames queued; a refused Close counted as sent | a refused call changed state |
| memory | `wipe` zeroed the length, not the capacity | bytes left by compaction survived the wipe |
| memory | streamed text did not reserve for the carried partial character | an extra reallocation, outside `try_reserve_exact` |
| handshake | absolute-form targets were accepted | the target's authority could differ from the `Host` the policy checked |
| handshake | `HeadReader` resumed after an error | bytes after a bad head could parse as a fresh head |
| handshake | empty extension list elements across fields were stored as is | `extensions()` could fail on a head that was accepted |
| logging | `ServerHandshake`'s `Debug` printed the query; `ClientHandshake`'s printed header values | a token in a query or `Authorization` could reach logs |
| docs | `accept` did not warn that Tier 1 accepts any `Host` | a private-address service was open to DNS rebinding by default |

In 0.9 the whole crate was checked again, permessage-deflate included.
The defects found are fixed with a test each:

| Area | Defect | Effect before the fix |
|---|---|---|
| close | a connection built without `with_keepalive` had no timer at all | a peer that never answered the Close held the connection |
| input | the full input buffer was compacted on every feed | a caller feeding after each event paid a full-buffer copy per event (quadratic) |
| deflate | inflation in compress-lib 0.6 cost O(output so far) per call | a message split into tiny frames cost quadratic CPU; fixed in compress-lib 0.7 |
| deflate | a message ending inside a DEFLATE block was accepted | the cut-off tail reached the application as data; 1007 since compress-lib 0.7 |
| deflate | a compressed message was counted and lent before it was valid | counters and `detach_message` saw a message that then failed |
| frames | `detach_message` depended on whether a compaction had moved the message | the result changed with how the input was split |
| timers | `on_time(Millis(u64::MAX))` matched the unset-timer marker | a deadline at the end of the clock never fired |
| handshake | a client accepted a 101 whose `Upgrade` named something else | a response that is not a WebSocket upgrade opened a connection |

The decompressor also takes a 9-bit window when 8 was agreed, as zlib
sends; refusing it would break interoperability for 256 bytes of window.

Fixed in 0.10, with a test each (`tests/fixes_0_10.rs`, `tests/wipe.rs`,
`tests/deflate.rs`):

| Area | Defect | Effect before the fix |
|---|---|---|
| memory | a frame header reserved reassembly space for the length it claimed | 14 bytes per connection held up to 1 MiB that `release_memory` could not free |
| timers | no default timer ended a message that stopped arriving | a peer held its reassembly buffer for as long as the TCP connection lived |
| memory | buffers that held message bytes were freed or regrown unzeroed | `wipe` could not reach those copies |
| deflate | compressed text was checked as UTF-8 only once the whole message was inflated | a bad first byte held up to `max_message` of output until the last fragment |

## Reporting a vulnerability

Open a private security advisory on the repository
(https://github.com/jamesgober/ws-net/security/advisories/new), or write to
the address in `Cargo.toml`'s `authors`.
