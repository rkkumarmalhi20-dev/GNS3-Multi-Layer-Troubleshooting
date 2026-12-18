# Network Troubleshooting Case Study (v2, includes host-to-gateway tests)

> **Evidence scope (read first).** The evidence set is 25 images: 12 `show vlan brief` / `show ip interface brief` captures from three IOU switches (IOU1, IOU2, IOU3), 1 topology diagram with written requirements, and 11 VPCS host screenshots in which each PC pings its default gateway. There is **no** inter-VLAN ping, traceroute, `show ip route`, OSPF, ACL, NAT, DHCP, trunk or router (R1/R2/R3) CLI output. This report documents what the evidence proves (VLAN creation, port assignment, SVI addressing and state, and host-to-gateway reachability) and marks everything else UNKNOWN. **The stated access requirements and end-to-end routing are NOT verified by this evidence.**

> **Chronology.** The images carry no on-screen timestamps. Order is taken from the *author-supplied filenames* (`Before_…` / `After_…`), which is author-asserted evidence, plus the CLI content itself (for example the `Method` column: `NVRAM` vs `manual`). The host ping screenshots (`H01`–`H11`) are not labelled before/after; see §12 for why they can only be post-fix.

**Evidence IDs:** `E01`–`E12` = switch CLI, `E13` = topology, `H01`–`H11` = host tests. Full mapping in `evidence/EVIDENCE_MAP.md`.

---

## 1. Lab Title

**Multi-Site Layer 3 Switch Lab Troubleshooting: VLAN Creation, SVI Addressing and Interface-State Faults Across Three IOU Switches**

---

## 2. Executive Summary

The lab is a GNS3 network of three routers (R1, R2, R3), three IOU Layer 3 switches (IOU1, IOU2, IOU3), six downstream switches and 11 VPCS hosts across six VLANs (9, 31, 33, 43, 57, 62), each with a /24 subnet and a .254 gateway, joined by /30 links. The topology also states access-control requirements between VLANs.

Before troubleshooting, the switch CLI shows missing VLANs, a VLAN with no ports, absent SVIs, SVIs administratively down, and a transposed digit in the VLAN 9 gateway (`19.230.159.254` instead of `19.203.159.254`). After the fixes, the CLI shows all six VLANs populated and all six SVIs `up/up` with the designed addresses, and **all 11 PCs successfully ping their own default gateway (5/5 replies each)**. That restores and proves host-to-gateway connectivity. Inter-VLAN routing, inter-router routing, ACL behaviour and the written requirements are **not evidenced**, and three addressing anomalies (stray IP on IOU2 Et0/2, duplicate /30 label, no uplink IP on IOU3) remain unresolved in the evidence.

---

## 3. Scenario and Objective

**CONFIRMED (E13, topology annotations):**
- Documentation goal: "before and after troubleshooting pics; testing to meet requirements".
- Requirements:
  1. PC1 can access VLAN 43 and VLAN 57.
  2. PC6 can access VLAN 62 and can't access PC5.
  3. VLAN 31 can only access VLAN 33.
  4. No VLAN access VLAN 9.

**Assumptions / INFERENCE:**
- Requirements 2–4 imply traffic filtering (likely ACLs); no ACL evidence exists, so the mechanism is UNKNOWN.
- Requirement 2 alongside Requirement 3 (PC5 is in VLAN 31, which may reach VLAN 33, yet PC6 in VLAN 33 may not reach PC5) implies direction-dependent or stateful filtering. This is an interpretation of the text, not a proven design.
- Requirement 1 (PC1 sits in VLAN 9) versus Requirement 4 implies replies must be allowed while new sessions into VLAN 9 are blocked. INFERENCE.
- No routing protocol is named anywhere; OSPF is not evidenced. Routing method: UNKNOWN.

---

## 4. Network Topology

### Observed topology (E13)

```
                        Cloud1
                          |
R2 ----23.9.223.0/30---- R1 ----223.19.73.0/30---- R3
 |.2                      |.2                       |.1
 |203.112.59.0/30         |30.222.41.0/30           |30.222.41.0/30
 |.1                      |.1                       |.2
IOU1                     IOU2                      IOU3
 |    \                   |    \                    |    \
Switch1 Switch4        Switch2 Switch6           Switch5 Switch3
 PC1,PC11  PC7,PC5      PC10,PC6   PC2            PC4,PC8,PC9  PC3
 VLAN 9    VLAN 31      VLAN 33    VLAN 43        VLAN 57      VLAN 62
```

Notes:
- The label `30.222.41.0/30` appears on **two different links** (R1–IOU2 and R3–IOU3). CONFIRMED as labelled; whether it is an intentional fault, a typo or real configuration is UNKNOWN.
- Switch1–Switch6 are drawn as plain GNS3 switches. The IOU-to-switch links are not proven to be trunks; the host tests are consistent with access-port behaviour (one VLAN per link) but do not prove it.
- Interface names are not on the diagram; port-to-switch mapping is inferred from VLAN membership (HIGH CONFIDENCE, supported by the host pings in §12).

### IP/VLAN Table

| Device | Interface | VLAN | IP Address | Subnet | Gateway | Evidence |
|---|---|---|---|---|---|---|
| IOU1 | Vlan9 (SVI) | 9 | 19.230.159.254 (before) → 19.203.159.254 (after) | 19.203.159.0/24 per topology; mask not visible on switch | n/a | E12 → E10, E13 |
| IOU1 | Vlan31 (SVI) | 31 | 33.131.119.254 | 33.131.119.0/24 per topology | n/a | E12, E10, E13 |
| IOU1 | Ethernet0/3 | routed (not in VLAN list) | 203.112.59.1 (NVRAM) | 203.112.59.0/30 per topology | n/a | E10, E12, E13 |
| IOU1 | Ethernet0/1 / 0/2 | 9 / 31 (access) | none | — | — | E03 |
| IOU2 | Vlan33 (SVI) | 33 | 67.124.166.254 | 67.124.166.0/24 per topology | n/a | E11, E13 |
| IOU2 | Vlan43 (SVI) | 43 | 91.153.229.254 | 91.153.229.0/24 per topology | n/a | E11, E13 |
| IOU2 | Ethernet0/3 | routed | 30.222.41.1 (NVRAM) | 30.222.41.0/30 per topology | n/a | E08, E11, E13 |
| IOU2 | Ethernet0/2 | routed/unknown | **203.112.59.21 (NVRAM)** | Not visible; matches no topology link | n/a | E08, E11 |
| IOU2 | Ethernet0/1 / 1/0 | 33 / 43 (access) | none | — | — | E05 |
| IOU3 | Vlan57 (SVI) | 57 | 102.11.141.254 | 102.11.141.0/24 per topology | n/a | E09, E13 |
| IOU3 | Vlan62 (SVI) | 62 | 111.221.19.254 | 111.221.19.0/24 per topology | n/a | E09, E13 |
| IOU3 | Ethernet0/2 / 0/1 | 57 / 62 (access) | none | — | — | E06 |
| IOU3 | uplink to R3 | not shown | **No IP on any physical interface** (topology expects .2 of 30.222.41.0/30) | — | — | E07, E09, E13 |
| PC1 | VPCS | 9 | 19.203.159.1/24 | 19.203.159.0/24 | 19.203.159.254 | H01 |
| PC11 | VPCS | 9 | Not visible (ping only) | — | pinged 19.203.159.254 | H11 |
| PC5, PC7 | VPCS | 31 | Not visible (ping only) | — | pinged 33.131.119.254 | H05, H07 |
| PC10 | VPCS | 33 | 67.124.166.1/24 | 67.124.166.0/24 | 67.124.166.254 | H10 |
| PC6 | VPCS | 33 | 67.124.166.2/24 | 67.124.166.0/24 | 67.124.166.254 | H06 |
| PC2 | VPCS | 43 | 91.153.229.1/24 | 91.153.229.0/24 | 91.153.229.254 | H02 |
| PC4 | VPCS | 57 | 102.11.141.1/24 | 102.11.141.0/24 | 102.11.141.254 | H04 |
| PC8 | VPCS | 57 | 102.11.141.2/24 | 102.11.141.0/24 | 102.11.141.254 | H08 |
| PC9 | VPCS | 57 | 102.11.141.3/24 | 102.11.141.0/24 | 102.11.141.254 | H09 |
| PC3 | VPCS | 62 | 111.221.19.1/24 | 111.221.19.0/24 | 111.221.19.254 | H03 |
| R1, R2, R3 | all | Not visible | Only .1/.2 link octets labelled on diagram | /30 labels on diagram | Not visible | E13 |

VLAN for each PC comes from the topology bubbles (E13); the host screenshots do not show VLAN IDs.

---

## 5. Technologies Used

| Technology | Where Used | Evidence | Confidence |
|---|---|---|---|
| VLANs | IOU1 (9, 31), IOU2 (33, 43), IOU3 (57, 62) | E02–E06 | CONFIRMED |
| Access-port VLAN assignment | IOU1 Et0/1, Et0/2; IOU2 Et0/1, Et1/0; IOU3 Et0/2, Et0/1 | E03, E05, E06; hosts reach SVIs (H01–H11) | CONFIRMED (membership); access *mode* is HIGH CONFIDENCE |
| SVIs (gateways) | Vlan9/31 (IOU1), Vlan33/43 (IOU2), Vlan57/62 (IOU3) | E09–E12; answered pings H01–H11 | CONFIRMED |
| IPv4 addressing / subnetting | Topology plan, SVIs, VPCS hosts (/24) | E08–E13, H01–H10 | CONFIRMED |
| ICMP (ping) host-to-gateway tests | All 11 PCs | H01–H11 | CONFIRMED |
| Routed (L3) physical ports | IOU1 Et0/3, IOU2 Et0/2, Et0/3 | E08, E10–E12 | HIGH CONFIDENCE (no `no switchport` shown) |
| `ip routing` on IOUs | — | Not shown | UNKNOWN |
| Trunking | Not evidenced | — | UNKNOWN |
| OSPF / static routing | Not evidenced | — | UNKNOWN |
| ACLs | Implied by requirements only | E13 text | INFERENCE |
| DHCP, DNS, NTP, NAT | Not evidenced | — | UNKNOWN |

---

## 6. Initial Faulty State

### Initial Evidence

| Evidence | Observation | Confidence |
|---|---|---|
| E01 (IOU3) | Only VLAN 1 exists; all 16 ports (Et0/0–Et3/3) are in it. No VLAN 57/62. | CONFIRMED |
| E07 (IOU3) | All 16 physical interfaces `unassigned`, up/up; only `Vlan1`, administratively down. | CONFIRMED |
| E02 (IOU2) | VLAN 33 exists (Et0/1). No VLAN 43 in visible rows; right side of output cut off. | CONFIRMED |
| E08 (IOU2) | No SVIs for VLAN 33/43. Et0/2 = 203.112.59.21, Et0/3 = 30.222.41.1 (both `NVRAM`). | CONFIRMED |
| E04 (IOU1) | VLAN 9 absent. VLAN 31 exists with no ports. Et0/1, Et0/2, Et0/3 in no VLAN. | CONFIRMED |
| E12 (IOU1) | Vlan9 = **19.230.159.254**, Vlan31 = 33.131.119.254; both `NVRAM`, `administratively down / down`. | CONFIRMED |
| E13 (topology) | Required VLAN 9 gateway is 19.203.159.254. | CONFIRMED |

Which hosts could communicate before the fixes: **UNKNOWN**. No pre-fix ping or traceroute exists. (The pre-fix state is, however, strongly implied: IOU2 and IOU3 had no SVI at the .254 gateway addresses at all, E07/E08.)

---

## 7. Observed Symptoms

| # | Symptom | Evidence | Affected Area | Confidence |
|---|---|---|---|---|
| 1 | VLAN 57 and 62 do not exist on IOU3; all ports in VLAN 1 | E01 | IOU3 | CONFIRMED |
| 2 | IOU3 has no SVIs and no routed IP addresses | E07 | Gateways for 102.11.141.0/24, 111.221.19.0/24 | CONFIRMED |
| 3 | VLAN 43 absent on IOU2; no SVI for VLAN 33 or 43 | E02, E08 | IOU2 | CONFIRMED |
| 4 | VLAN 9 absent on IOU1; VLAN 31 has no member ports | E04 | IOU1 | CONFIRMED |
| 5 | IOU1 Vlan9 and Vlan31 SVIs administratively down | E12 | IOU1 gateways | CONFIRMED |
| 6 | IOU1 Vlan9 IP differs from topology (19.230.… vs 19.203.…) | E12 vs E13 | VLAN 9 gateway | CONFIRMED |
| 7 | IOU2 Et0/2 holds 203.112.59.21, matching no topology link | E08, E11, E13 | IOU2 routed port | CONFIRMED (value) / HIGH CONFIDENCE (fault) |
| 8 | 30.222.41.0/30 labelled on two links | E13 | R1–IOU2, R3–IOU3 | CONFIRMED (label) |
| 9 | IOU3 has no IP on any physical port; topology expects a /30 address toward R3 | E07, E09, E13 | IOU3–R3 link | HIGH CONFIDENCE |
| 10 | Pre-fix host connectivity | None | — | UNKNOWN |

Symptoms 1–6 are configuration-state observations. No failed ping exists in the evidence.

---

## 8. Troubleshooting Timeline

Order follows the author-supplied `Before_` / `After_` filenames.

### Step 1 — Check VLAN database on IOU3
**Test/Command:**
```text
IOU3(config)#do show vlan brief
```
**Observed Output:** Only VLAN 1 and legacy VLANs 1002–1005; all ports in VLAN 1.
**Interpretation:** No site VLANs on IOU3.
**Next Investigation:** Check Layer 3 interfaces.
**Finding:** CONFIRMED. **Evidence:** E01.

### Step 2 — Check IPs on IOU3
**Test/Command:**
```text
IOU3(config)#do sh ip int br
```
**Observed Output:** Everything `unassigned`, up/up; Vlan1 administratively down.
**Interpretation:** No gateway SVIs and no uplink address on IOU3.
**Next Investigation:** Repeat on IOU2 and IOU1.
**Finding:** CONFIRMED. **Evidence:** E07.

### Step 3 — Check IOU2 VLANs and addressing
**Test/Command:**
```text
IOU2(config)#do show vlan brief
IOU2(config)#do show ip interface brief
```
**Observed Output:** VLAN 33 (Et0/1) present, VLAN 43 not (E02). No SVIs; Et0/2 = 203.112.59.21, Et0/3 = 30.222.41.1 (E08).
**Interpretation:** VLAN 43 and both SVIs missing. Et0/3 matches the topology; Et0/2's address matches no documented link.
**Next Investigation:** Check IOU1.
**Finding:** CONFIRMED (state); Et0/2 anomaly HIGH CONFIDENCE. **Evidence:** E02, E08.

### Step 4 — Check IOU1 VLANs and SVI state
**Test/Command:**
```text
IOU1#show vlan brief
IOU1(config-if)#do show ip interface brief
```
**Observed Output:** VLAN 9 missing, VLAN 31 empty (E04). Vlan9 = 19.230.159.254, Vlan31 = 33.131.119.254, both `NVRAM` and `administratively down` (E12).
**Interpretation:** Four overlapping faults: missing VLAN 9, empty VLAN 31, shut SVIs, and a wrong Vlan9 address. The address fault is only visible by comparing the CLI with the diagram.
**Next Investigation:** Create/populate VLANs, correct the IP, enable the SVIs.
**Finding:** CONFIRMED. **Evidence:** E04, E12, E13.
*Observation:* Et0/1 and Et0/2 are absent from every VLAN in E04. Access ports assigned to a non-existent VLAN are hidden by IOS in `show vlan brief`, but trunk or routed ports are hidden too. INFERENCE only.

### Step 5 — Apply VLAN fixes and re-check
**Test/Command:**
```text
IOU1(config-if)#do show vlan brief
IOU2(config-if)#do show vlan brief
IOU3(config-if)#do sho vla brie
```
**Observed Output:** IOU1: VLAN 9 (Et0/1), VLAN 31 (Et0/2) (E03). IOU2: VLAN 33 (Et0/1), VLAN 43 (Et1/0) (E05). IOU3: VLAN 57 (Et0/2), VLAN 62 (Et0/1) (E06).
**Interpretation:** VLANs exist and ports are members. The configuration commands themselves are not visible.
**Next Investigation:** Confirm SVIs.
**Finding:** CONFIRMED. **Evidence:** E03, E05, E06.

### Step 6 — Apply SVI fixes and re-check
**Test/Command:**
```text
IOU3(config-if)#do sho ip inte brie
IOU1(config-if)#do show ip interface brief
IOU2(config-if)#do show ip interface brief
```
**Observed Output:** IOU3: Vlan57 102.11.141.254, Vlan62 111.221.19.254 (E09). IOU1: Vlan9 **19.203.159.254**, Vlan31 33.131.119.254 (E10). IOU2: Vlan33 67.124.166.254, Vlan43 91.153.229.254 (E11). All `manual`, `up/up`.
**Interpretation:** All six SVIs exist, are enabled and match the topology gateways; the Vlan9 transposition is corrected.
**Next Investigation:** Test from the hosts.
**Finding:** CONFIRMED. **Evidence:** E09, E10, E11.

### Step 7 — Host-to-gateway tests from every PC
**Test/Command:**
```text
PC1>  ip 19.203.159.1/24 19.203.159.254      PC1>  ping 19.203.159.254
PC4>  ip 102.11.141.1/24 102.11.141.254      PC4>  ping 102.11.141.254
(same pattern on PC2, PC3, PC6, PC8, PC9, PC10; PC5, PC7, PC11 show the ping only)
```
**Observed Output:** Each PC receives 5 of 5 echo replies from its own .254 address, `ttl=255`, 0.3–1.0 ms (H01–H11). The `ip` command output confirms `255.255.255.0` and the gateway on eight hosts.
**Interpretation:** The host → access switch → SVI path works in all six VLANs, including VLAN 9 whose gateway was corrected. `ttl=255` indicates the reply came from the directly attached L3 device (the IOU SVI) rather than from a routed hop.
**Next Investigation (not in evidence):** Inter-VLAN pings, routing tables and ACL tests to check the written requirements.
**Finding:** CONFIRMED (5/5 replies on 11 hosts); TTL interpretation HIGH CONFIDENCE. **Evidence:** H01–H11.

### Recommended Additional Evidence (not performed in the screenshots)
`show ip route`, `show running-config | section interface`, `show interfaces trunk`, `show access-lists`, inter-VLAN and cross-site pings, traceroute.

---

## 9. Root Cause Analysis

| # | Root Cause | Technology | Symptom Caused | Evidence | Confidence |
|---|---|---|---|---|---|
| 1 | VLANs 57/62 never created on IOU3 | VLAN | S1 | E01, E06 | CONFIRMED |
| 2 | VLAN 43 not created on IOU2 | VLAN | S3 | E02, E05 | CONFIRMED |
| 3 | VLAN 9 not in database, VLAN 31 without ports on IOU1 | VLAN / access ports | S4 | E04, E03 | CONFIRMED |
| 4 | SVIs missing on IOU2/IOU3 | Gateway interfaces | S2, S3 | E07, E08, E09, E11 | CONFIRMED |
| 5 | IOU1 SVIs administratively shut | Interface state | S5 | E12, E10 | CONFIRMED |
| 6 | Vlan9 IP transposed (19.230 vs 19.203) | IPv4 addressing | S6 | E12, E13, E10 | CONFIRMED |
| 7 | Stray 203.112.59.21 on IOU2 Et0/2 | IPv4 addressing | S7 | E08, E11 | HIGH CONFIDENCE (not shown corrected) |
| 8 | Duplicate 30.222.41.0/30 on two links | IPv4 design | S8 | E13 | INFERENCE |
| 9 | No uplink IP on IOU3 | L3 link | S9 | E07, E09 | HIGH CONFIDENCE (not shown corrected) |

**Root Cause #6 (detail)**
- *Problem:* Gateway address digits transposed (19.230.159.254 vs 19.203.159.254).
- *Evidence:* E12 shows the wrong value, E13 the required value, E10 the corrected value, and H01/H11 show PC1 and PC11 pinging 19.203.159.254 successfully.
- *Impact:* Hosts using 19.203.159.254 as gateway could not have been answered by an SVI numbered in 19.230.159.0/24, and the SVI was also shut. (Predicted from addressing logic; no pre-fix ping was captured.)
- *Confidence:* CONFIRMED (fault and correction); impact before the fix is HIGH CONFIDENCE.

**Interaction of faults:** On IOU1 the missing VLAN, empty VLAN 31, shut SVIs and wrong IP all give the same outward symptom (no gateway for the hosts). Fixing only one would not have restored service, so each layer had to be checked in turn.

---

## 10. Corrective Actions

The correcting commands are **not visible** in any screenshot. Everything below is a *reconstructed example, not directly visible in the evidence*; only the resulting state is proven.

**Fix #1 — Missing/empty VLANs (IOU1, IOU2, IOU3)**
- *Incorrect state:* E01, E02, E04.
- *Reconstructed example:*
```text
vlan 9
vlan 31
interface Ethernet0/1
 switchport mode access
 switchport access vlan 9
```
(repeat per switch / VLAN / port as in E03, E05, E06)
- *Result proven by:* E03, E05, E06, and host replies H01–H11.

**Fix #2 — Missing SVIs (IOU2, IOU3)**
- *Reconstructed example:*
```text
interface Vlan57
 ip address 102.11.141.254 255.255.255.0
 no shutdown
```
- The /24 mask is an assumption from the topology; hosts are /24 (H01–H10) and pings succeed, which is consistent with it but does not display the SVI mask.
- *Result proven by:* E09, E11, H02–H10.

**Fix #3 — Wrong address and shutdown on IOU1 SVIs**
- *Reconstructed example:*
```text
interface Vlan9
 ip address 19.203.159.254 255.255.255.0
 no shutdown
interface Vlan31
 no shutdown
```
- *Result proven by:* E10 (versus E12), H01, H05, H07, H11.

**Not corrected in evidence:** IOU2 Et0/2 stray IP, IOU3 uplink address, duplicate /30 label, any routing or filtering.

---

## 11. Before vs After Evidence

| Area | Before | After | Evidence |
|---|---|---|---|
| IOU1 VLAN 9 | Absent | Present, Et0/1 | E04 → E03 |
| IOU1 VLAN 31 | Present, no ports | Et0/2 member | E04 → E03 |
| IOU1 Vlan9 SVI | 19.230.159.254, admin down | 19.203.159.254, up/up | E12 → E10 |
| IOU1 Vlan31 SVI | 33.131.119.254, admin down | 33.131.119.254, up/up | E12 → E10 |
| IOU2 VLAN 43 | Absent | Present, Et1/0 | E02 → E05 |
| IOU2 SVIs | None | Vlan33, Vlan43 up/up | E08 → E11 |
| IOU2 Et0/2 | 203.112.59.21 | 203.112.59.21 (unchanged) | E08, E11 |
| IOU3 VLANs | None | VLAN 57 (Et0/2), 62 (Et0/1) | E01 → E06 |
| IOU3 SVIs | None | Vlan57, Vlan62 up/up | E07 → E09 |
| IOU3 uplink IP | None | None | E07, E09 |
| Host → gateway | Not captured | 11/11 PCs, 5/5 replies | H01–H11 |
| Trunking / routing / OSPF / ACL | Not shown | Not shown | — |
| Inter-VLAN connectivity | Not shown | Not shown | — |

The before/after pairs prove configuration change. The only "after" connectivity proof is host-to-gateway; there is no "before" ping to contrast with it.

---

## 12. Verification

| Test | Expected Result | Actual Result | Status | Evidence |
|---|---|---|---|---|
| VLANs on IOU1 | 9 and 31 with ports | VLAN 9 (Et0/1), 31 (Et0/2) | Verified | E03 |
| VLANs on IOU2 | 33 and 43 | 33 (Et0/1), 43 (Et1/0) | Verified | E05 |
| VLANs on IOU3 | 57 and 62 | 57 (Et0/2), 62 (Et0/1) | Verified | E06 |
| SVI addresses match topology | .254 of each /24 | All six match | Verified (address); SVI mask not shown | E09–E11 |
| SVIs up/up | up/up | up/up | Verified | E09–E11 |
| PC1, PC11 → 19.203.159.254 (VLAN 9) | Reply | 5/5 | Verified | H01, H11 |
| PC5, PC7 → 33.131.119.254 (VLAN 31) | Reply | 5/5 | Verified | H05, H07 |
| PC6, PC10 → 67.124.166.254 (VLAN 33) | Reply | 5/5 | Verified | H06, H10 |
| PC2 → 91.153.229.254 (VLAN 43) | Reply | 5/5 | Verified | H02 |
| PC4, PC8, PC9 → 102.11.141.254 (VLAN 57) | Reply | 5/5 | Verified | H04, H08, H09 |
| PC3 → 111.221.19.254 (VLAN 62) | Reply | 5/5 | Verified | H03 |
| Stray 203.112.59.21 on IOU2 Et0/2 resolved | Removed/explained | Still shown | **Not verified** | E11 |
| IOU3 uplink to R3 addressed | 30.222.41.2 (per topology) | No IP seen | **Not verified** | E09 |
| Trunk status | Up | No output | **Not verified** | — |
| Routing table / adjacency | Routes present | No output | **Not verified** | — |
| Inter-VLAN ping | Per requirements | No output | **Not verified** | — |
| Cross-site ping (R1/R2/R3 path) | Success | No output | **Not verified** | — |
| ACL requirements 1–4 | Per topology note | No output | **Not verified** | — |

**Why the host pings are post-fix.** They answer from the SVI gateway addresses. Before the fixes, IOU2 and IOU3 had no SVIs (E07, E08) and IOU1's Vlan9 held the wrong address and was shut (E12), so those pings could not have succeeded at that time. This is HIGH CONFIDENCE reasoning, not a timestamp.

**What 5/5 gateway replies do not prove.** They do not show that traffic can leave the VLAN; a gateway can answer its own SVI address while routing, uplinks or ACLs are broken.

---

## 13. Troubleshooting Methodology

The evidence supports a bottom-up sequence:
1. **Interface state:** physical ports up/up; SVIs administratively down (E07, E12).
2. **VLAN database and port membership:** `show vlan brief` on every switch.
3. **Layer 3 interfaces:** `show ip interface brief` for addresses, `Method` (`NVRAM` vs `manual`) and state.
4. **Compare with the design:** the transposed Vlan9 address was found only by checking the CLI against the diagram.
5. **Host-to-gateway test:** each host's own gateway (H01–H11), the first end-to-end proof.

Layers not yet reached in the evidence: routing table, inter-router adjacency, ACL policy, inter-VLAN tests. Checking lower layers first matters because a missing VLAN or shut SVI would make every higher-layer test fail and send the engineer chasing false routing or ACL problems.

---

## 14. What Made This Troubleshooting Difficult?

- **Overlapping faults on one device (IOU1):** four independent faults all produce "hosts cannot reach gateway".
- **Hidden ports:** ports in a non-existent VLAN vanish from `show vlan brief` (INFERENCE for E04).
- **Subtle data fault:** `19.230` vs `19.203` looks correct at a glance and only fails when read digit by digit.
- **Inherited versus entered config:** the `NVRAM` / `manual` column separated pre-loaded configuration from changes made during the session.
- **Design-level anomalies** (stray IP, duplicate /30 label, no IOU3 uplink IP) cannot be found with VLAN checks.
- **Masking:** until the gateways answered, routing and ACL behaviour could not be tested at all. Whether fixing the gateway layer exposed a further fault is **not documented**.

---

## 15. Lessons Learned

1. `show vlan brief` shows membership of existing VLANs only; ports in missing VLANs disappear from it.
2. `administratively down` needs `no shutdown`; it is a configuration state, not a cabling fault.
3. Compare CLI output with the design digit by digit (19.230 vs 19.203).
4. The `Method` column (`NVRAM` vs `manual`) separates inherited configuration from changes.
5. `show ip interface brief` does not show masks, so a clean output does not prove the subnet is right.
6. A successful ping to the default gateway proves the local VLAN and SVI only, not routing or policy.
7. Capture a failing ping before the fix so the repair has a measurable before and after.
8. Do not call a lab solved until the written requirements are tested, both the permits and the denies.

---

## 16. Skills Demonstrated

| Skill | Evidence |
|---|---|
| VLAN troubleshooting | E01–E06 |
| IPv4 / subnetting verification | E10, E12 vs E13; host /24 settings H01–H10 |
| Interface-state analysis | E07, E12 |
| SVI / gateway configuration | E09–E11 |
| Host-level connectivity testing (VPCS) | H01–H11 |
| CLI troubleshooting and before/after capture | E01–E12 |
| Reading design documents against CLI output | E13 |
| Trunk, routing-table, OSPF, ACL troubleshooting | **Not demonstrated** in the evidence |

---

## 17. Interview Explanation

"I built a three-site GNS3 lab with three Layer 3 switches, three routers and six VLANs, and checked it against a written set of access requirements. The switches were incomplete: IOU3 had none of its VLANs or gateways, IOU2 was missing VLAN 43 and both gateways, and IOU1 was missing VLAN 9, had an empty VLAN 31, shut gateways, and a VLAN 9 address with two digits swapped. I worked bottom-up with `show vlan brief` and `show ip interface brief`, and found the address error by comparing the output with my topology. I created and assigned the VLANs, corrected the address and enabled the gateways, re-ran the same commands, and then pinged each gateway from every PC. All eleven got five of five replies. That proves the VLAN and gateway layer. I have not yet captured the inter-VLAN, routing and ACL tests, so the written requirements are still to be verified. The lesson was to compare every address against the design and not treat a successful gateway ping as proof the whole network works."

---

## 18. GitHub README

See `../README.md` (concise version for recruiters and engineers).

---

## 19. Repository Structure

See `../README.md` and `evidence/EVIDENCE_MAP.md`. Files are prefixed with their evidence ID (`E01`–`E13`, `H01`–`H11`).

---

## 20. Recommended Missing Evidence

**Already provided:** `show vlan brief` and `show ip interface brief` on all three IOUs (before and after), topology with requirements, and 11 host-to-gateway pings.

**Would strengthen the case study (missing):**
- A failing ping from a host **before** the fix (the biggest gap).
- `show running-config` (or `| section interface`) on each IOU: masks, `no switchport`, `ip routing`, any ACLs.
- `show interfaces trunk` / `show interfaces <int> switchport` for IOU-to-switch and IOU-to-router links.
- `show ip route` on IOU1/2/3 and R1/R2/R3; routing-protocol output if one is used.
- `show access-lists` with counters, and ACL application on interfaces.
- Inter-VLAN and cross-site pings for each requirement: PC1 → VLAN 43 and 57, PC6 → VLAN 62, PC6 ↛ PC5, VLAN 31 → only VLAN 33, nothing → VLAN 9.
- `traceroute` across the R2–R1–R3 path.
- Evidence about IOU2 Et0/2 (203.112.59.21) and IOU3's uplink address.
- The clean (pre-fault) configuration and the fault-injection commands.

---

## 21. Final Evidence Summary

| Finding | Evidence Available? | Confidence |
|---|---|---|
| VLAN 57/62 missing on IOU3 then created | Yes (E01, E06) | CONFIRMED |
| VLAN 43 missing on IOU2 then created | Yes (E02, E05) | CONFIRMED |
| VLAN 9 missing / VLAN 31 empty on IOU1 then populated | Yes (E04, E03) | CONFIRMED (order from author-supplied filenames) |
| IOU1 Vlan9 IP wrong, then corrected | Yes (E12, E10, E13) | CONFIRMED |
| IOU1 SVIs admin down then up | Yes (E12, E10) | CONFIRMED |
| IOU2/IOU3 SVIs absent then up/up | Yes (E07–E11) | CONFIRMED |
| All six SVI IPs match topology | Yes | CONFIRMED (address); SVI mask UNKNOWN |
| Each of 11 PCs reaches its own gateway | Yes (H01–H11) | CONFIRMED |
| Host pings occurred after the fixes | Partial | HIGH CONFIDENCE |
| Ports are access mode | Partial | HIGH CONFIDENCE |
| IOU2 Et0/2 203.112.59.21 is a fault | Partial | HIGH CONFIDENCE; not shown fixed |
| IOU3 has no uplink IP | Partial | HIGH CONFIDENCE; not shown fixed |
| Duplicate 30.222.41.0/30 is a real fault | Partial | INFERENCE |
| Pre-fix host connectivity failed | No | UNKNOWN |
| Trunking, routing, OSPF working | No | UNKNOWN |
| ACLs enforce the four requirements | No | UNKNOWN |
| Inter-VLAN / end-to-end connectivity | No | UNKNOWN |
