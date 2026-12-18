# Multi-Site IOU Switch Troubleshooting Lab

![GNS3](https://img.shields.io/badge/lab-GNS3-blue) ![Cisco IOU](https://img.shields.io/badge/platform-Cisco%20IOU-lightgrey) ![Scope](https://img.shields.io/badge/verified-VLAN%20%26%20gateway%20layer-brightgreen) ![Routing](https://img.shields.io/badge/routing%20%2F%20ACLs-not%20yet%20evidenced-orange)

A GNS3 troubleshooting case study: three Layer 3 switches, three routers, six VLANs and 11 hosts. VLAN, SVI-addressing and interface-state faults were identified from CLI evidence, fixed, and verified with host pings. Every claim carries a confidence label, and anything the screenshots do not prove is marked as such.

## At a glance

| | |
|---|---|
| **Platform** | GNS3, Cisco IOU L3 switches, VPCS hosts |
| **Scope** | 3 IOU switches, 3 routers, 6 VLANs, 11 PCs |
| **Faults found** | Missing VLANs, VLAN with no ports, missing SVIs, shut SVIs, transposed gateway digits |
| **Verified** | VLAN membership, SVI state and addresses, 11/11 host-to-gateway pings |
| **Not yet verified** | Inter-VLAN routing, cross-site routing, ACL requirements |

## Network Topology

![Topology with VLAN subnets and access requirements](topology/E13-topology-with-requirements.png)

### Requirements written on the topology

1. PC1 can access VLAN 43 and VLAN 57.
2. PC6 can access VLAN 62 and can't access PC5.
3. VLAN 31 can only access VLAN 33.
4. No VLAN can access VLAN 9.

### Addressing plan

| VLAN | Subnet | Gateway | Switch | Hosts |
|---|---|---|---|---|
| 9 | 19.203.159.0/24 | 19.203.159.254 | IOU1 | PC1, PC11 |
| 31 | 33.131.119.0/24 | 33.131.119.254 | IOU1 | PC5, PC7 |
| 33 | 67.124.166.0/24 | 67.124.166.254 | IOU2 | PC6, PC10 |
| 43 | 91.153.229.0/24 | 91.153.229.254 | IOU2 | PC2 |
| 57 | 102.11.141.0/24 | 102.11.141.254 | IOU3 | PC4, PC8, PC9 |
| 62 | 111.221.19.0/24 | 111.221.19.254 | IOU3 | PC3 |

## Troubleshooting approach

Bottom-up: interface state → VLAN database and port membership → SVI addresses and state → compare with the design → fix → re-run the same commands → ping the gateway from every host.

## Faults and evidence

| # | Fault | Device | Before | After |
|---|---|---|---|---|
| 1 | VLANs 57, 62 missing; no SVIs | IOU3 | [E01](evidence/before/E01-iou3-vlan-brief-before.png), [E07](evidence/before/E07-iou3-ip-int-brief-before.png) | [E06](evidence/after/E06-iou3-vlan-brief-after.png), [E09](evidence/after/E09-iou3-ip-int-brief-after.png) |
| 2 | VLAN 43 missing; no SVIs | IOU2 | [E02](evidence/before/E02-iou2-vlan-brief-before.png), [E08](evidence/before/E08-iou2-ip-int-brief-before.png) | [E05](evidence/after/E05-iou2-vlan-brief-after.png), [E11](evidence/after/E11-iou2-ip-int-brief-after.png) |
| 3 | VLAN 9 missing; VLAN 31 without ports | IOU1 | [E04](evidence/before/E04-iou1-vlan-brief-before.png) | [E03](evidence/after/E03-iou1-vlan-brief-after.png) |
| 4 | SVIs administratively down | IOU1 | [E12](evidence/before/E12-iou1-ip-int-brief-before.png) | [E10](evidence/after/E10-iou1-ip-int-brief-after.png) |
| 5 | Vlan9 address `19.230.159.254` instead of `19.203.159.254` | IOU1 | [E12](evidence/before/E12-iou1-ip-int-brief-before.png) | [E10](evidence/after/E10-iou1-ip-int-brief-after.png) |

### Example: the transposed gateway digits (IOU1 Vlan9)

Before (`19.230.159.254`, `NVRAM`, administratively down):

![IOU1 interface summary before](evidence/before/E12-iou1-ip-int-brief-before.png)

After (`19.203.159.254`, `manual`, up/up):

![IOU1 interface summary after](evidence/after/E10-iou1-ip-int-brief-after.png)

## Verification

| Check | Result | Evidence |
|---|---|---|
| VLANs populated on IOU1, IOU2, IOU3 | Pass | [E03](evidence/after/E03-iou1-vlan-brief-after.png), [E05](evidence/after/E05-iou2-vlan-brief-after.png), [E06](evidence/after/E06-iou3-vlan-brief-after.png) |
| Six SVIs up/up with the designed addresses | Pass | [E09](evidence/after/E09-iou3-ip-int-brief-after.png), [E10](evidence/after/E10-iou1-ip-int-brief-after.png), [E11](evidence/after/E11-iou2-ip-int-brief-after.png) |
| Each of 11 PCs pings its own gateway, 5/5 replies | Pass | [evidence/host-tests/](evidence/host-tests/) |
| Inter-VLAN and cross-site reachability | Not tested | — |
| The four access requirements | Not tested | — |

Host test example (PC1, VLAN 9):

![PC1 pings its gateway](evidence/host-tests/H01-PC1-ping-gateway.png)

## Evidence conventions

| Label | Meaning |
|---|---|
| **CONFIRMED** | A screenshot directly proves it |
| **HIGH CONFIDENCE** | Strongly supported by several observations, not directly shown |
| **INFERENCE** | Reasonable interpretation; evidence is incomplete |
| **UNKNOWN** | Not enough evidence |

Evidence IDs: `E01`–`E13` are switch CLI and topology images, `H01`–`H11` are host tests. [evidence/EVIDENCE_MAP.md](evidence/EVIDENCE_MAP.md) maps each image to its observation and confidence.

## Lessons learned

- Compare CLI output with the design digit by digit.
- `show vlan brief` hides ports that belong to missing VLANs.
- A gateway ping proves the local VLAN and SVI only, not routing or policy.
- Capture a failing test before the fix so the repair is measurable.

## Limitations

- No pre-fix ping, so the "before" connectivity state is inferred from configuration.
- No routing, trunk, ACL or router (R1/R2/R3) output.
- Unresolved anomalies: `203.112.59.21` on IOU2 Et0/2, a duplicated `30.222.41.0/30` label, and no IP on IOU3's uplink.
- Fix commands and fault-injection commands were not captured; the report labels its command examples as reconstructed.
- Before/after order comes from filenames, not timestamps.

## Roadmap

- [ ] Capture failing pings from before the fix
- [ ] Add `show ip route`, trunk and router interface output
- [ ] Test each access requirement (permits and denies) and capture ACL counters
- [ ] Add final `show running-config` for every device in a `configs/` folder

## Documentation

| File | Contents |
|---|---|
| [documentation/troubleshooting-report.md](documentation/troubleshooting-report.md) | Full case study: symptoms, timeline, root causes, verification |
| [documentation/fault-injection.md](documentation/fault-injection.md) | Faults visible in the "before" evidence |
| [documentation/technical-review.md](documentation/technical-review.md) | Self-review of gaps in the evidence |
| [documentation/screenshot-checklist.md](documentation/screenshot-checklist.md) | Capture checklist for future labs |
| [evidence/EVIDENCE_MAP.md](evidence/EVIDENCE_MAP.md) | Image → observation → significance → confidence |

## Repository layout

```text
.
├── README.md
├── LICENSE
├── topology/            topology with requirements (E13)
├── evidence/
│   ├── EVIDENCE_MAP.md
│   ├── before/          E01, E02, E04, E07, E08, E12
│   ├── after/           E03, E05, E06, E09, E10, E11
│   └── host-tests/      H01–H11 gateway pings
└── documentation/
```

## License

MIT, see [LICENSE](LICENSE).
