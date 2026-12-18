# Technical Review (senior-engineer pass)

Review of `troubleshooting-report.md`. Issues are listed with the evidence that would resolve them.

| # | Issue | Type | What would fix it |
|---|---|---|---|
| 1 | No failing ping before the fixes. "Before" state is inferred from config only. | Missing before/after evidence | Capture `ping` from a host (e.g. PC1 to 19.203.159.254) while the fault exists. |
| 2 | Fix commands are not visible; the report's commands are reconstructed. | Unsupported detail | Paste the config-mode session or `show archive config differences`. |
| 3 | SVI masks are unproven. | Unsupported conclusion | `show running-config interface Vlan9` etc. |
| 4 | Gateway pings only prove the local VLAN and SVI. The four requirements are untested. | Overreach risk | Inter-VLAN pings and ACL counters for each permit and deny. |
| 5 | No routing, trunk or router evidence. Topology implies L3 reachability across R1/R2/R3. | Missing evidence | `show ip route`, `show interfaces trunk`, router interface output. |
| 6 | IOU2 Et0/2 `203.112.59.21` and IOU3's missing uplink IP are flagged but unexplained. | Unresolved anomaly | `show running-config interface Ethernet0/2`; confirm cabling in GNS3. |
| 7 | Duplicate `30.222.41.0/30` label might be a diagram typo; classed INFERENCE. | Symptom vs cause | Router interface addresses, or correct the diagram. |
| 8 | Two requirements read as contradictory (VLAN 31 may reach VLAN 33, but PC6 may not reach PC5). | Ambiguous design | State the intended mechanism (ACL placement, established-only). |
| 9 | Captures show several config-mode prompts, which makes the session look like configuring rather than troubleshooting. | Looks artificial | Add a short fault-injection log and a clean `Pre-fault` capture. |
| 10 | Host IPs for PC5, PC7, PC11 are not visible. | Missing evidence | Add `show ip` on those VPCS. |

## Technically sound points

- Zero-tolerance for unproven claims: every conclusion carries a confidence label.
- The `Method` column (`NVRAM` vs `manual`) is used correctly to separate inherited from entered configuration.
- `ttl=255` is interpreted as a reply from the directly attached L3 device, which is standard behaviour.

## Overall

Strong evidence for the VLAN and SVI layer, and a sound documentation method. The case study becomes convincing for a "multi-layer" claim only after items 1, 4 and 5 are added.
