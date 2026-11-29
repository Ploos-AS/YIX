# OpenBGPD bilateral lab v0.1

SPDX-License-Identifier: CC-BY-4.0

Target: OpenBSD 8.0 native OpenBGPD. Proposed configuration fixtures, not syntax-tested or executed. See [topology and isolation gate](../../docs/openbgpd-reference-lab.md).

Use two disposable verified OpenBSD guests on a disconnected virtual switch, with console access only. Assign the respective peering addresses from the topology. No default route, NAT, physical uplink or production VPN. Disable IP forwarding for this control-plane-only experiment. Verify PF permits TCP/179 only between the two explicit lab neighbors on the isolated interface. Never apply these fixtures directly to a public VPS.

Each router explicitly originates one synthetic IPv4 and one IPv6 prefix. Install matching local discard routes in the guest before activation; no real destinations or transit are required. Separate IPv4 and IPv6 sessions are intentional. Exact prefix filters, neighbor-AS enforcement, origin and path-length checks restrict inbound routes; outbound policy permits only the local fixture prefixes. Maximum-prefix limit is four per session, a lab guardrail, not a production recommendation.

## Validation

1. Review local bgpd.conf(5) for the target version. Copy the corresponding fixture to a temporary file and run doas bgpd -n -f /path/to/fixture. Stop if syntax validation fails.
2. Confirm isolation, addresses and local discard routes. Install the validated config in the disposable guest only, preserving any existing configuration. Start bgpd with rcctl.
3. Inspect bgpctl show summary and bgpctl show rib on both guests. Expect two established sessions and exactly one accepted remote prefix per address family, with the remote ASN and direct peer next hop. Verify advertised routes using the target version's bgpctl syntax.
4. Record actual results and configuration hashes. Negative filtering, prefix-limit behavior and route withdrawal require separate tests; no pass is claimed.
5. Stop bgpd, remove test routes and destroy or disconnect the disposable fabric. Do not attach guests to external networks while the lab configuration is active.

No production route-server, RPKI, IRR or forwarding behavior is implemented. No physical conformance is claimed. Syntax and runtime validation are mandatory before use.
