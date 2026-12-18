# Evidence Map

Format: image → observation → significance → confidence. Chronology for before/after comes from the author-supplied filenames (asserted, not timestamped), not from on-screen timestamps.

## Assumption check (second pass)

| Item | Result |
|---|---|
| "E12 is earlier than E10" | Supported by filenames (`Before_…` / `After_configuring_…`) and by the `NVRAM` vs `manual` Method column. Not timestamped. |
| "Et0/1 and Et0/2 on IOU1 were assigned to missing VLANs" (E04) | **Assumption.** Trunk or routed mode would also hide them. Kept as INFERENCE. |
| "Ports are access mode" | **Assumption.** No `show interfaces switchport`. HIGH CONFIDENCE at most. |
| "SVI masks are /24" | **Assumption.** `show ip interface brief` has no masks. Hosts are /24 (H01–H10) and pings work, which is consistent but not proof. |
| "Gateway pings happened after the fix" | Reasoned, not timestamped: the .254 SVIs did not exist on IOU2/IOU3 earlier (E07, E08). HIGH CONFIDENCE. |
| "TTL 255 means the reply came from the directly attached L3 device" | Interpretation of standard behaviour. HIGH CONFIDENCE. |
| IOU2 Et0/2 `203.112.59.21` is a fault | **Assumption.** It matches no link on the diagram, but its purpose is unknown. HIGH CONFIDENCE. |
| Duplicate `30.222.41.0/30` is a real problem | **Assumption.** May be a label typo. INFERENCE. |
| Trunking, routing, OSPF, ACLs | No evidence either way. UNKNOWN. |

## Switch CLI evidence

| ID | File | Observation | Significance | Confidence |
|---|---|---|---|---|
| E01 | before/E01-iou3-vlan-brief-before.png | Only VLAN 1 (all 16 ports) plus legacy VLANs | IOU3 lacks VLAN 57/62 | CONFIRMED |
| E02 | before/E02-iou2-vlan-brief-before.png | VLAN 33 (Et0/1); no VLAN 43; output truncated on right | IOU2 lacks VLAN 43 | CONFIRMED (visible rows) |
| E04 | before/E04-iou1-vlan-brief-before.png | No VLAN 9; VLAN 31 with no ports; Et0/1–0/3 absent from all VLANs | IOU1 VLAN faults | CONFIRMED |
| E07 | before/E07-iou3-ip-int-brief-before.png | All interfaces `unassigned`; only Vlan1 (admin down) | No gateways, no uplink IP on IOU3 | CONFIRMED |
| E08 | before/E08-iou2-ip-int-brief-before.png | No SVIs; Et0/2 = 203.112.59.21, Et0/3 = 30.222.41.1 (NVRAM) | Missing SVIs; Et0/2 anomaly | CONFIRMED / HIGH CONFIDENCE (anomaly) |
| E12 | before/E12-iou1-ip-int-brief-before.png | Vlan9 = 19.230.159.254, Vlan31 = 33.131.119.254, `NVRAM`, admin down; Et0/3 = 203.112.59.1 | Wrong Vlan9 IP; shut SVIs | CONFIRMED |
| E03 | after/E03-iou1-vlan-brief-after.png | VLAN 9 (Et0/1), VLAN 31 (Et0/2) | IOU1 VLANs fixed | CONFIRMED |
| E05 | after/E05-iou2-vlan-brief-after.png | VLAN 33 (Et0/1), VLAN 43 (Et1/0) | IOU2 VLANs fixed | CONFIRMED |
| E06 | after/E06-iou3-vlan-brief-after.png | VLAN 57 (Et0/2), VLAN 62 (Et0/1) | IOU3 VLANs fixed | CONFIRMED |
| E09 | after/E09-iou3-ip-int-brief-after.png | Vlan57 102.11.141.254, Vlan62 111.221.19.254, manual, up/up; no IP on physical ports | IOU3 gateways fixed; uplink still unaddressed | CONFIRMED / HIGH CONFIDENCE (uplink) |
| E10 | after/E10-iou1-ip-int-brief-after.png | Vlan9 19.203.159.254, Vlan31 33.131.119.254, manual, up/up; top line partly cut off | IOU1 gateways fixed | CONFIRMED |
| E11 | after/E11-iou2-ip-int-brief-after.png | Vlan33 67.124.166.254, Vlan43 91.153.229.254, up/up; Et0/2 still 203.112.59.21 | IOU2 gateways fixed; anomaly persists | CONFIRMED |
| E13 | topology/E13-topology-with-requirements.png | Topology, VLAN subnets, 4 requirements, duplicate 30.222.41.0/30 label | Design reference | CONFIRMED |

## Host test evidence (all post-fix, HIGH CONFIDENCE on timing)

| ID | File | Command / result | Host IP (if shown) | Confidence |
|---|---|---|---|---|
| H01 | host-tests/H01-PC1-ping-gateway.png | ping 19.203.159.254: 5/5, ttl=255 | 19.203.159.1/24 | CONFIRMED |
| H02 | host-tests/H02-PC2-ping-gateway.png | ping 91.153.229.254: 5/5 | 91.153.229.1/24 | CONFIRMED |
| H03 | host-tests/H03-PC3-ping-gateway.png | ping 111.221.19.254: 5/5 | 111.221.19.1/24 | CONFIRMED |
| H04 | host-tests/H04-PC4-ping-gateway.png | ping 102.11.141.254: 5/5 | 102.11.141.1/24 | CONFIRMED |
| H05 | host-tests/H05-PC5-ping-gateway.png | ping 33.131.119.254: 5/5 | Not shown | CONFIRMED |
| H06 | host-tests/H06-PC6-ping-gateway.png | ping 67.124.166.254: 5/5 | 67.124.166.2/24 | CONFIRMED |
| H07 | host-tests/H07-PC7-ping-gateway.png | ping 33.131.119.254: 5/5 | Not shown | CONFIRMED |
| H08 | host-tests/H08-PC8-ping-gateway.png | ping 102.11.141.254: 5/5 | 102.11.141.2/24 | CONFIRMED |
| H09 | host-tests/H09-PC9-ping-gateway.png | ping 102.11.141.254: 5/5 | 102.11.141.3/24 | CONFIRMED |
| H10 | host-tests/H10-PC10-ping-gateway.png | ping 67.124.166.254: 5/5 | 67.124.166.1/24 | CONFIRMED |
| H11 | host-tests/H11-PC11-ping-gateway.png | ping 19.203.159.254: 5/5 | Not shown | CONFIRMED |

Reply times range about 0.29–1.0 ms; all replies show ttl=255.
