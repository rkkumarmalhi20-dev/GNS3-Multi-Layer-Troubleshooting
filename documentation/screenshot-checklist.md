# Screenshot Checklist

Capture these in order and name files with a numeric prefix. Tick what already exists.

## Design and fault injection
- [ ] 01 Clean topology (GNS3) with addressing plan
- [ ] 02 Working baseline: `show vlan brief`, `show ip interface brief`, `show ip route` on each device
- [ ] 03 Fault-injection commands (one screenshot per fault)

## Initial failure
- [ ] 04 Failing pings for each requirement, from the relevant PCs
- [ ] 05 Host `show ip` for every PC

## Investigation (one per layer)
- [x] 06 `show vlan brief` on IOU1, IOU2, IOU3 (E01, E02, E04)
- [x] 07 `show ip interface brief` on IOU1, IOU2, IOU3 (E07, E08, E12)
- [ ] 08 `show interfaces trunk` and `show interfaces <int> switchport`
- [ ] 09 `show ip route`, plus routing-protocol neighbour output if used
- [ ] 10 `show access-lists` and interface ACL application
- [ ] 11 Router interface summaries (R1, R2, R3)

## Fixes
- [ ] 12 Each fix command and an immediate re-check
- [x] 13 After-state VLANs and SVIs (E03, E05, E06, E09, E10, E11)

## Verification
- [x] 14 Host-to-gateway pings (H01–H11)
- [ ] 15 Inter-VLAN pings for each permit and each deny in the requirements
- [ ] 16 Cross-site ping and traceroute
- [ ] 17 ACL counters showing the denies were hit
- [ ] 18 Final `show running-config` from every device
- [ ] 19 Final topology image
