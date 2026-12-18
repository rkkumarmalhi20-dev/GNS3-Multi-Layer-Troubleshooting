# Fault Injection (to be completed)

No fault-injection commands were provided, so none are written here. The evidence suggests the following starting state; confirm which items were deliberate.

| Fault | Device | Suggested by |
|---|---|---|
| VLAN 9 omitted | IOU1 | E04 |
| VLAN 31 left without ports | IOU1 | E04 |
| Vlan9 IP digits transposed (19.230.159.254) | IOU1 | E12 |
| Vlan9 and Vlan31 shut | IOU1 | E12 |
| VLANs and SVIs omitted | IOU2, IOU3 | E01, E02, E07, E08 |
| Stray IP 203.112.59.21 on Et0/2 | IOU2 | E08 |
| 30.222.41.0/30 labelled on two links | R1–IOU2, R3–IOU3 | E13 |

Add the commands used to create each fault, in the order you applied them.
