# OpenBGPD route-server lab v0.1

SPDX-License-Identifier: CC-BY-4.0

Candidate OpenBSD 8.0 fixtures, not syntax-tested or executed. Use four verified disposable guests on the disconnected fabric defined in [topology](../../../docs/openbgpd-reference-lab.md). No uplink, default gateway, NAT or production VPN. Disable IPv4 and IPv6 forwarding on all guests; restrict PF to explicit lab BGP peers. Route server originates no prefixes. Consider an explicit forwarding-blocking PF policy on the server and verify it before testing.

A, B and C each peer with RS AS64515 over separate IPv4 and IPv6 sessions. The server uses route-server mode and enforces neighbor AS on imports; clients disable first-AS enforcement only on the explicit RS sessions because transparent route-server updates retain the originating participant AS. Exact prefix/origin and path-length filters remain in place. Each client exports only its own fixture prefixes. Server exports each authorized prefix to the other two participants only. Maximum-prefix four is a synthetic guardrail. Verify actual OpenBGPD route-server directive and behavior against local bgpd.conf(5); syntax-check all four fixtures with bgpd -n before activation. Stop on errors.

## Acceptance cases

- RS-LAB-01: isolation, forwarding disabled and syntax validation on all guests.
- RS-LAB-02: six established sessions on server; two per participant.
- RS-LAB-03: each participant accepts exactly two remote prefixes per family; AS path contains originating participant ASN only, next hop is originating participant (not RS). Verify IPv6 link-local scope if applicable.
- RS-LAB-04: server accepts only authorized exact prefixes and origins; verify actual received negative updates using isolated test sender as described in filtering lab. Verify first-AS and prefix-limit behavior separately.
- RS-LAB-05: selective export: temporarily deny one authorized prefix to one client on server, validate and reload, confirm withdrawal only for that client; restore and verify. No community controls implemented yet.
- RS-LAB-06: verify no participant forwarding by server using forwarding settings, PF and isolated packet observations. Control-plane RIB alone is insufficient.
- RS-LAB-07: stop server and verify remote route withdrawal after negotiated timers; restart and verify recovery.
- RS-LAB-08: optional bilateral coexistence: merge a validated A–B bilateral neighbor and exact filters into disposable A/B client configs, verify both paths, stop RS and verify bilateral routes remain. Existing bilateral fixtures are unchanged; combined fixtures not supplied.
- RS-LAB-09: restore originals, stop daemons and destroy/disconnect fabric.

Record versions, hashes, deadlines, expected/actual observations, evidence and PASS/FAIL/NOT_TESTED/NOT_APPLICABLE with reasons. Verify sender emission before claiming receiver rejection. No production conformance: RPKI, IRR, community policy, redundant servers and independent failure domains remain outstanding. Single RS does not satisfy Micro or Regional redundancy requirements. No RFC 7947 compliance claim until tested.
