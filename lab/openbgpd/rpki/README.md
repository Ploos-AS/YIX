# OpenBGPD RPKI origin validation lab v0.1

SPDX-License-Identifier: CC-BY-4.0

Candidate static VRP fixture for OpenBSD 8.0. No cryptographic ROA validation, live cache or runtime testing claimed. Use the isolated four-guest [route-server lab](../route-server/README.md) and its unchanged participant configurations. Replace only the disposable RS configuration after validating bgpd -n. Verify local bgpd.conf(5) syntax for roa-set and ovs invalid; stop on errors. No external connectivity.

A has matching VRPs, B has deliberately mismatched origin VRPs, C has no covering VRPs. Both address families follow the same matrix. Existing exact prefix, origin and export filters remain; final inbound Invalid rejection must override all prior allows. NotFound does not bypass authorization. Verify actual accepted RIB and advertised routes on each client; inspect validation state and evidence of received updates. Do not equate absence of a route with proof of ROV rejection.

## Cases

- ROV-01: Valid A IPv4/IPv6 accepted and exported.
- ROV-02: Invalid B IPv4/IPv6 rejected despite prefix authorization.
- ROV-03: NotFound C IPv4/IPv6 accepted only under existing authorization.
- ROV-04: Valid but unauthorized prefix rejected.
- ROV-05: VRP change triggers revalidation and withdrawal.
- ROV-06: Missing or stale data triggers documented fail-closed operational gate.
- ROV-07: Restoration requires fresh validated data and explicit recovery.
- ROV-08: Cleanup and isolation verified.

For ROV-04 use a separate synthetic sender and matching VRP for an otherwise unauthorized documentation prefix; confirm receipt and rejection. For ROV-05 change A's VRP origin to another private ASN, syntax-check and reload; observe withdrawal, restore and verify recovery. Record whether revalidation requires explicit action on the target release. Restore original fixture after each case.

## Freshness and future validator integration

Static roa-set data has no inherent cache freshness or cryptographic provenance. It cannot test real RTR expiry or validator failure. For ROV-06/07 first document a tabletop procedure: on missing, invalid or expired validated data, block route-server exports or stop the route-server service; do not silently replace data with an empty set and resume. Require verified fresh data, successful configuration validation and explicit operator recovery before reopening. Record tabletop evidence separately; runtime cases remain NOT_TESTED until a validator and failure harness exist.

Candidate production pipeline: rpki-client validates signed objects using approved trust anchors, produces OpenBGPD-compatible VRP output; a separate controlled update process validates output, checks freshness and provenance, stages configuration, syntax-checks, reloads and observes withdrawals. Keep last known good data only within a documented freshness window. Define expiry threshold, alerting, rollback and independent monitoring before production. No live trust anchors, fetching, cron or deployment commands are provided here. A future isolated signed test repository or RTR fixture is needed for end-to-end validation.

Record versions, hashes, deadlines, observations and evidence for each case. PASS/FAIL/NOT_TESTED/NOT_APPLICABLE with reasons. This is partial evidence toward RS-03 only; no conformance claim. Stop all daemons and destroy the isolated fabric after tests.
