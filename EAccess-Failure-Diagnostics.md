# EAccess Failure Diagnostics

> *Moved from lich-5 `docs/connection/eaccess-failure-diagnostics.md` on 2026-11-17 (lich-5 `main` at `ef9059e`). The code is authoritative; if this page and the code disagree, the code wins and this page needs an update.*

> *Probed: written with lich-5 #1570 (merged 2026-09-08). Stage names and log lines re-checked against lich-5 v5.25.1 on 2026-12-06.*

## Overview

`EAccess.auth` is a single linear exchange -- TCP connect, TLS handshake, then a
K/A/M/F/G/P/C/L command sequence over one blocking socket (see
[EAccess Protocol Analysis](https://github.com/elanthia-online/lich-5/wiki/EAccess-Protocol-Analysis) for the protocol itself). Historically,
a failure anywhere in that chain surfaced as one of a handful of generic exception types
(`Errno::*`, `OpenSSL::SSL::SSLError`, `AuthenticationError`, a bare `StandardError`, or just "timed
out after 30s" from the outer watchdog) with no indication of *which* stage failed. Two very
different root causes -- "the load balancer in front of 7910 is dropping packets" and "the account's
password is wrong" -- could both eventually surface as "authentication failed," several layers away
from the log line a responder would actually need.

This document defines the failure-stage taxonomy `EAccess` now logs on, so a log line's stage name
maps to a specific, actionable probable cause instead of requiring someone to re-read the protocol
exchange from scratch during an incident.

## Design

Each stage is wrapped so that on failure, `EAccess` logs (at `warn`, `Lich.log`):

```
warn: EAccess stage '<stage>' failed after <duration>s (<ExceptionClass>: <message>) -- likely cause: <probable cause>
```

**Never logged:** the account password (obfuscated or not), the session `KEY`, or the account's
character list (the `C` response). `M`/`F`/`L`'s raw response text IS included in their exception
messages (and therefore in the stage log line) -- these are short, low-sensitivity protocol status
tokens (`NEW_TO_GAME`, `PROBLEM\t1`, etc.), not secrets, and the exact token is genuinely useful for
diagnosis. The `A` response is different: it can be a real Simutronics rejection token or an
unrecognized/garbled response. Its log line includes only the last whitespace-delimited token of the
response (as `Error(<token>)`) plus the *derived classification* (recognized-rejection vs.
divergence, see `.classify_a_response_failure`). The rest of the response body is not logged -- an
unrecognized response is exactly the case most likely to contain something unexpected (an HTML
intercept page from a WAF, a truncated fragment, etc.) that shouldn't be assumed safe to log verbatim.

## Stage Taxonomy

| # | Stage (exact log name) | Trigger (code) | Confirmed cause(s) | Probable cause hint |
|---|---|---|---|---|
| 1 | `tcp_connect:main` (the auth connection) or `tcp_connect:pem_bootstrap` (the separate connection `download_pem` makes when no cert is pinned yet) | `Socket.tcp(..., connect_timeout:)` raises `SocketError` (DNS resolution failure from `getaddrinfo`, before any TCP attempt), `IO::TimeoutError` (no answer within `CONNECT_TIMEOUT`, 5s -- Ruby's fast-fallback connector raises this rather than `Errno::ETIMEDOUT` for a hostname such as `eaccess.play.net`), or `Errno::ECONNREFUSED` (connection actively refused) | Hostname doesn't resolve, packets are being dropped, or the host is reachable but nothing is listening on 7910 | Logged hint (one fixed string for every `tcp_connect` failure): `firewall/routing/load-balancer silently dropping packets (probable), or the host actively refusing (distinct cause)`. Reading the exception class: `SocketError` points at upstream DNS or the local resolver, not Simutronics. `IO::TimeoutError` points at a firewall, routing, or load balancer silently dropping packets. `ECONNREFUSED` means the service is down, or the port is wrong, on an otherwise-reachable host -- a different remediation from a timeout |
| 2 | `tls_handshake:main` or `tls_handshake:pem_bootstrap` | `ssl_socket.connect` (or `ssl.connect` for the bootstrap path) raises `OpenSSL::SSL::SSLError` | TLS negotiation failure (protocol/cipher mismatch), or `certificate verify failed (self-signed certificate)` when the server's certificate no longer matches the pinned `simu.pem` | Logged hint: TLS termination misconfiguration (not probable on its own). A `certificate verify failed` message means the certificate changed -- see #3 |
| 3 | `cert_pin_mismatch` | `verify_pem`: peer cert != locally pinned `simu.pem` | Certificate changed since last pin | **Rarely reached in practice.** The pinned `simu.pem` is the only trust anchor (`VERIFY_PEER`), so a rotated or substituted certificate fails the TLS handshake first, as `tls_handshake:main` with `certificate verify failed (self-signed certificate)`. Nothing re-pins automatically. To accept a legitimate rotation, delete `simu.pem` from the data directory; the next login downloads and pins the new certificate. A legitimate rotation and a MITM look identical at that point. This branch, which logs its own line and re-pins, fires only if a different certificate still passes verification. |
| 4 | `k_response` | No response to `K`, or an empty one (`MALFORMED_K_RESPONSE`) | Connection closed immediately post-handshake, or a malformed hash key | A relay or the EAccess target itself behind 7910 (possible) -- previously indistinguishable from a stage-5 (`a_response`) failure, since a malformed K silently produced garbage password bytes that only failed two steps later |
| 5 | `a_response` | `K` succeeded; `A` response doesn't match `/KEY\t.../ ` | Two distinct sub-cases, now classified separately (see below) | (a) recognized rejection token (`REJECT`/`NORECORD`/`INVALID`/`PASSWORD`) -- normal, expected, not a backend issue; (b) unrecognized/empty/malformed response -- application/backend divergence (possible) |
| 6 | `m_response` | `A` succeeded; `M` response doesn't match `/^M\t/` | Session accepted, but the very next command fails | Session-affinity issue on a load-balanced backend (possible) -- credentials are known-good at this point, which rules out #5 entirely |
| 7 | `entitlement_response` | `F` returns no recognized tier (`NORMAL`/`PREMIUM`/`TRIAL`/`INTERNAL`/`FREE`, or `NEW_TO_GAME` on the generator path), or any `F`/`G`/`P`/`C` read raises (non-legacy path). `G`/`P`/`C` responses are not otherwise checked | Valid session, valid `M`, but the per-game entitlement pipeline breaks for the requested `game_code` | A backend/DB dependency specific to entitlements, not the auth path itself |
| 8 | `l_response` | `L` response doesn't match `/^L\tOK\t/` -- including a well-formed `L\tPROBLEM\t...`. On the generator path this raises `AuthenticationError` `GENERATOR_NOT_AVAILABLE` instead | Protocol/backend divergence at the final step | Same "unrecognized response" class as #5b, at the last step instead of the first |
| 9 | *(cross-cutting, not its own `stage` call)* | The outer 30s `auth_with_timeout` watchdog fires | A hang with no exception at all | Answers "which stage" using the last-entered-stage marker rather than nothing, the actual gap this taxonomy closes -- see the watchdog log line below |

Stage 1 refines the reviewer's original "TCP timeout/refusal" bucket (three causes -- DNS,
timeout, refusal -- rather than one); 5's (a)/(b) split refines "K succeeds, but authentication
command fails." Stages 3, 4, 6, 7, 8, and 9 are new relative to the original 4-stage list.

The watchdog logs this line, then raises `error: timed out authenticating with EAccess after <timeout>s`:

```
warn: EAccess timed out after <timeout>s while in stage '<stage>'
```

`<stage>` is `connect (pre-stage)` if no stage had started.

A `tcp_connect` timeout raises `IO::TimeoutError`. `Authenticator` retries it like any other non-fatal
error: up to 3 attempts, waiting 5s and then 10s between them, before falling back to web login
(when a fallback is available). The faster hand-off it uses for unreachable-endpoint errors does not
cover `IO::TimeoutError`.

`CHARACTER_NOT_FOUND` (the requested character isn't in the `C` response) is raised between stages 7
and 8, so it has no stage log line.

The `cert_pin_mismatch` line does not use the generic format:

```
warn: EAccess stage 'cert_pin_mismatch' -- peer certificate differs from the pinned <path>; re-pinning automatically. Expected on a legitimate cert rotation, but indistinguishable here from a MITM presenting a different certificate. was:
<certificate>
```

**Not implemented (out of scope for this pass):** distinguishing a truncated/partial `sysread` from
a genuine short response -- `EAccess.read` remains a single `sysread(PACKET_SIZE)` call. If a
response is ever found to legitimately span multiple TCP segments in practice, this would need a
read-until-delimiter loop, not just better logging.

## Where this shows up

- `EAccess.socket` / `EAccess.download_pem` -- stages 1-2 (connect and TLS handshake)
- `EAccess.verify_pem` -- stage 3 (cert comparison, called from `EAccess.socket` and `EAccess.auth`)
- `EAccess.auth` -- stages 4-8 (the K/A/M/F/G/P/C/L exchange)
- `EAccess.auth_with_timeout` -- stage 9 (reports the last stage that was entered when the
  watchdog fires, if the thread was killed mid-stage)
