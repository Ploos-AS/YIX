# Bilateral peering tests v0.1

SPDX-License-Identifier: CC-BY-4.0

Manual test suite for the two OpenBSD 8.0 fixtures. No execution or passing results are claimed. Read [lab setup](README.md) and [isolation gate](../../docs/openbgpd-reference-lab.md). Use disposable guests, never public routers.

| ID | Test | Expected result |
|---|---|---|
| BIL-01 | Isolation gate | Both guests disconnected from external networks; no default route or forwarding; restricted PF |
| BIL-02 | Syntax | bgpd -n succeeds for both fixtures |
| BIL-03 | IPv4 sessions | A and B each report IPv4 session Established |
| BIL-04 | IPv6 sessions | A and B each report IPv6 session Established |
| BIL-05 | IPv4 routes | A accepts 198.51.100.128/25 via 192.0.2.12 AS64513; B accepts 198.51.100.0/25 via 192.0.2.11 AS64512 |
| BIL-06 | IPv6 routes | A accepts 2001:db8:200::/48 via B IPv6 peer AS64513; B accepts 2001:db8:100::/48 via A IPv6 peer AS64512 |
| BIL-07 | Export | Each peer advertises only its own exact prefix for each family |
| BIL-08 | Withdrawal | Removing each network statement in turn withdraws that prefix while other family remains established |
| BIL-09 | Restoration | Restoring original validated fixture restores expected routes |
| BIL-10 | Session recovery | Stopping one daemon removes its remote routes after convergence; restarting restores sessions and routes |
| BIL-11 | Cleanup | Both daemons stopped and disposable fabric disconnected or destroyed |

## Procedure

1. Record guest versions, fixture SHA256 hashes, topology, addresses, routes, forwarding and firewall evidence. Stop if BIL-01 or BIL-02 fails. Validate with bgpd -n -f using each guest's fixture.
2. Install the validated fixtures and matching local discard routes per setup guide. Start bgpd on both guests. Capture bgpctl show summary and bgpctl show rib on both. Inspect per-neighbor accepted and advertised routes using local bgpctl(8) syntax. Record exact prefixes, AS paths and next hops; distinguish accepted remote routes from locally originated routes and rejected Adj-RIB-In entries. IPv6 next hop must identify the direct peer; record any link-local next hop and interface explicitly.
3. For each of the four originated prefixes separately, save the original fixture, remove only its network statement, validate syntax and reload the originating daemon. Observe the remote accepted RIB until withdrawal or timeout; verify the other family remains established. Restore original configuration, validate and reload, verify restoration before the next case.
4. Stop one daemon using rcctl, observe session and route removal on the other guest, restart and verify recovery. Repeat in the other direction. Record elapsed time, negotiated timers and any graceful-restart behavior. Do not mistake stale retained routes for successful withdrawal.
5. Stop both daemons and clean up the disposable fabric. Record cleanup even if earlier tests fail.

Use a documented observation deadline per case (suggested 120 seconds for ordinary updates; session-loss deadline must account for negotiated timers and graceful restart). Record timeout as FAIL for the stated deadline, or NOT_TESTED if execution was blocked. Never fabricate evidence.

## Results and conformance

Copy bilateral-results-template.json for each run. Record observations and evidence references per test, including each direction and family where applicable. Allowed outcomes: PASS, FAIL, NOT_TESTED, NOT_APPLICABLE (explain exclusions). This suite provides partial evidence for ARCH-02 and PEER-02, and synthetic route-policy observations relevant to PEER-05. It does not establish those requirements in full: MTU, physical fabric, real participant authorization and independent implementation interoperability remain separate. No route-server, negative filtering or maximum-prefix enforcement test is claimed here. Do not publish secrets or production data.
