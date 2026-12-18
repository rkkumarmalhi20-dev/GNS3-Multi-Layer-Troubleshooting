# Fault Injection (evidence-derived)

The commands used to create the faults were not captured, so none are listed here. The table below is what the "before" screenshots show; it is not a record of what was typed.

| Fault | Device | Visible in |
|---|---|---|
| VLAN 9 absent from the VLAN database | IOU1 | E04 |
| VLAN 31 present with no member ports | IOU1 | E04 |
| Vlan9 address `19.230.159.254` (digits transposed) | IOU1 | E12 |
| Vlan9 and Vlan31 administratively down | IOU1 | E12 |
| VLANs and SVIs absent | IOU2, IOU3 | E01, E02, E07, E08 |
| Address `203.112.59.21` on Et0/2 | IOU2 | E08 |
| `30.222.41.0/30` labelled on two links | R1–IOU2, R3–IOU3 | E13 |

Which of these were injected on purpose, and which are original design quirks, is not stated in the evidence.
