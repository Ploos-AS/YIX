# YIX OpenBGPD monitoring v0.1

SPDX-License-Identifier: CC-BY-4.0

Proposed metric contract, alert rules and Grafana dashboard. No exporter implementation or live integration yet. Applies to isolated [route-server](../route-server/README.md) and [ROV](../rpki/README.md) labs. OPS-02 partial evidence only.

All YIX series carry stable exchange and router labels; additional labels below. One authoritative series per logical key; do not duplicate across scrapes. afi is ipv4 or ipv6. Peer is a stable opaque inventory ID, not a secret. Never use prefixes or AS paths as labels. Counts are gauges, not cumulative counters. Missing observations are omitted, not fabricated as zero.

| Metric | Type | Additional labels | Semantics |
|---|---|---|---|
| yix_collection_success | gauge | none | 1 only if complete current snapshot collected |
| yix_peer_expected | gauge | peer,afi | 1 for configured expected session; independent inventory source |
| yix_bgp_session_up | gauge | peer,afi | 1 established, 0 observed non-established |
| yix_bgp_session_uptime_seconds | gauge | peer,afi | Established duration; omit if unavailable |
| yix_bgp_prefixes | gauge | peer,afi,direction | received, accepted, advertised; omit unsupported counts |
| yix_bgp_prefix_limit | gauge | peer,afi | Configured positive limit |
| yix_bgp_prefix_limit_count | gauge | peer,afi | Count actually used by daemon for limit |
| yix_rov_routes | gauge | peer,afi,state | Received route observations by valid, invalid, notfound; not accepted-only RIB |
| yix_rpki_data_timestamp_seconds | gauge | none | Unix time of last successful validated data generation |
| yix_rpki_max_age_seconds | gauge | none | Configured maximum freshness window |
| yix_rpki_expected | gauge | none | 1 if live validator required; independent inventory |
| yix_rpki_data_available | gauge | none | 1 if validated dataset available and usable |

## Collection and integration

Future collector reads version-verified bgpctl control output with least privilege; do not grant unrestricted root or expose control socket. Keep endpoint private, use dedicated management access, restrict scrape sources. Collect expected inventory independently of daemon/exporter so missing sessions remain detectable. Prometheus job yix must have stable targets; target removal requires separate inventory coverage checks. No public listener or production VPN needed for lab. Static VRPs have no live freshness: omit live timestamp/availability and set expected=0 for static-only lab. Do not infer Invalid counts from accepted RIB. Document unsupported fields and actual prefix-limit count semantics.

Alert thresholds (80%, 1–2 minutes) are illustrative lab choices, not production policy. Alerts do not enforce fail-closed routing; the separate RPKI operational gate must do that. Rules assume unique exchange/router keys and independent inventory. Dashboard aggregates all selected datasource YIX series; use a dedicated lab datasource initially. No-data is unknown, not healthy. Import dashboard with datasource mapping; validate rules with promtool check rules and test with synthetic samples before activation.

## Acceptance

Verify healthy six sessions, expected route counts, one stopped peer, collector failure, missing expected session, threshold crossing, and live validator stale/missing data using synthetic metrics. Verify alert firing and clearing, dashboard no-data behavior and private endpoint. Record actual evidence, versions and configuration hashes. Static lab cannot demonstrate live validator expiry. No monitoring deployment, alert delivery or conformance claim. Fabric port monitoring remains separate.
