# Route filtering tests v0.1

SPDX-License-Identifier: CC-BY-4.0

Manual proposed tests; no execution claimed. Use only disposable isolated guests and the [isolation gate](../../../docs/openbgpd-reference-lab.md). Complete [bilateral baseline](../bilateral-tests.md) first. Use the filtering A and C fixtures with unchanged B. A peers with B and C; B and C do not peer directly. Keep forwarding disabled. Validate every configuration with bgpd -n before activation.

| ID | Case | Expected |
|---|---|---|
| FLT-01 | Baseline | Authorized routes accepted in both families |
| FLT-02 | Unauthorized prefix | Unlisted synthetic prefix rejected |
| FLT-03 | More specific | Unauthorized subnet of authorized prefix rejected |
| FLT-04 | Default route | Default rejected in both families |
| FLT-05 | Wrong origin | Authorized prefix with wrong origin rejected |
| FLT-06 | Wrong first AS | Update rejected or session closed according to implementation |
| FLT-07 | Excess prefixes | Configured prefix limit enforced; count semantics documented |
| FLT-08 | No unintended transit | A does not export B routes to C or C routes to B |
| FLT-09 | Recovery | Original policy and authorized routes restored |
| FLT-10 | Cleanup | Test announcements withdrawn and fabric destroyed |

## Evidence procedure

For each negative case, use an isolated synthetic test sender capable of emitting the intended update. Do not weaken the receiver policy to make a negative test possible. Record evidence that the update actually reached the receiver (local capture or appropriate pre-policy observation); absence from accepted RIB alone is insufficient. If sender policy prevents emission or the test harness cannot generate the case, record NOT_TESTED. Test both families and directions where applicable. Record accepted RIB, advertised RIB, session state and logs. Restore baseline between cases.

Use documentation-only prefixes for unauthorized and more-specific cases. Default route tests use synthetic BGP updates only, never install a real default gateway. Wrong origin and first-AS tests require a capable isolated injector; ordinary OpenBGPD origination may not produce the intended path. For excess-prefix testing establish whether the target version counts received or accepted prefixes. If necessary use a separate disposable receiver policy permitting enough synthetic prefixes to exercise the limit; document this as a distinct test configuration, not a pass of the unchanged baseline. Record threshold, observed action and recovery. No public network or production VPN may be attached.

For FLT-08 verify A accepts both B and C authorized prefixes and exports only A prefixes to each. Verify B and C do not receive each other's prefixes from A. This tests control-plane transit policy, not packet forwarding. Restore baseline and stop all daemons; disconnect or destroy the fabric.

Copy results-template.json for each run. Record versions, fixture hashes, observation deadlines, actual results and evidence. Use PASS, FAIL, NOT_TESTED or NOT_APPLICABLE with justification. These are synthetic bilateral tests, not proof of route-server compliance or production authorization. No test results supplied.
