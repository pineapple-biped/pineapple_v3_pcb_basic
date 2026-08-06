# Pineapple V3 Robot PCB — Basic

Basic (simplified) version of the Pineapple V3 robot PCBs. The leg IMU is simplified, so this build drops the separate calf board and uses fewer signal headers than the full version. Four boards total: `base`, `base_A`, `thigh`, and `arm`. Each board has its own folder containing the `.kicad_pcb`, `.kicad_sch`, and project files.

Exported Gerber files (ready for fabrication) are in the [`Gerbers/`](Gerbers) folder — one `_gbr.zip` per board.

Jump to: [Full Wiring Diagram](#full-wiring-diagram) · [Soldering Tips](#soldering-tips)

## Boards

| Board | Filename | Gerber | Quantity |
|:---:|:---:|:---:|:---:|
| <img src="IMG/pineapple_v3_base.png" width="220"> | [pineapple_v3_base](pineapple_v3_base) | [gbr.zip](Gerbers/pineapple_v3_base_gbr.zip) | 1 |
| <img src="IMG/pineapple_v3_base_A.png" width="220"> | [pineapple_v3_base_A](pineapple_v3_base_A) | [gbr.zip](Gerbers/pineapple_v3_base_A_gbr.zip) | 1 |
| <img src="IMG/pineapple_v3_thigh.png" width="220"> | [pineapple_v3_thigh](pineapple_v3_thigh) | [gbr.zip](Gerbers/pineapple_v3_thigh_gbr.zip) | 2 |
| <img src="IMG/pineapple_v3_arm.png" width="220"> | [pineapple_v3_arm](pineapple_v3_arm) | [gbr.zip](Gerbers/pineapple_v3_arm_gbr.zip) | 2 |

## PCB Specifications

| Item | Spec |
|:---|:---|
| Layers | 2 |
| Thickness | 1.6 mm |
| Copper weight | 1 oz |

## Bill of Materials

*(Ordering at least double the quantity is recommended.)*

### Combined total (full robot: base ×1, base_A ×1, thigh ×2, arm ×2)

**XT Series connector**

| Image | Footprint | Quantity | Note | Link |
|:---:|:---|:---:|:---|:---:|
| <img src="IMG/XT60PB.jpg" width="120"> | AMASS_XT60-M_1x02_P7.20mm_Vertical | 2 | XT60 male, vertical | [Buy](https://a.co/d/05qLNcoT) |
| <img src="IMG/XT30UPB.jpg" width="120"> | AMASS_XT30UPB-F_1x02_P5.0mm_Vertical | 5 | XT30 female, vertical board mount | [Buy](https://a.co/d/0cWJWlBO) |
| <img src="IMG/XT30UPB.jpg" width="120"> | AMASS_XT30UPB-M_1x02_P5.0mm_Vertical | 2 | XT30 male, vertical board mount | [Buy](https://a.co/d/0cWJWlBO) |
| <img src="IMG/XT30(2+2)PB.jpg" width="120"> | XT30_22_M_vertical | 11 | XT30 2+2 (power+signal) male, vertical | [Buy](https://a.co/d/0cWJWlBO) |
| <img src="IMG/XT30(2+2)PW.jpg" width="120"> | CONN-TH_4P-XT30PW-M | 4 | XT30 2+2 (power+signal) male, horizontal | [Buy](https://a.co/d/0cWJWlBO) |

**JST XH2.5 connector**

| Image | Footprint | Quantity | Note | Link |
|:---:|:---|:---:|:---|:---:|
| <img src="IMG/B2B-XH-A(LF)(SN).jpg" width="120"> | JST_XH_B2B-XH-A_1x02_P2.50mm_Vertical | 4 | JST XH 2-pin, 2.5 mm pitch, vertical | [Buy](https://www.digikey.com/en/mylists/list/J3JJPNNBFI) |

**JST GH1.25 Header**

| Image | Footprint | Quantity | Note | Link |
|:---:|:---|:---:|:---|:---:|
| <img src="IMG/BM02B-GHS-TBT(LF)(SN)_web(640x640).jpg" width="120"> | JST_GH_BM02B-GHS-TBT_1x02-1MP_P1.25mm_Vertical | 9 | JST GH 2-pin, 1.25 mm pitch, vertical SMD | [Buy](https://www.digikey.com/en/mylists/list/J3JJPNNBFI) |

**0603 SMD Resistor**

| Image | Footprint | Quantity | Note | Link |
|:---:|:---|:---:|:---|:---:|
| <img src="IMG/13_0603-(1608-metric)_web(640x640).webp" width="120"> | R_0603_1608Metric | 3 | 0603 SMD resistor, 120 Ω, CAN bus termination | [Buy](https://www.digikey.com/en/mylists/list/J3JJPNNBFI) |

**Mounting hardware**

| Image | Footprint | Quantity | Note | Link |
|:---:|:---|:---:|:---|:---:|
| <img src="IMG/510PQ3-BDVL._SL1500_.jpg" width="120"> | Plastic ring (nylon washer, M2.5) | 24 | Insulating plastic ring around each mounting hole | [Buy](https://a.co/d/06EkAW7E) |

---

### Per board

#### pineapple_v3_base (×1)

| Footprint | Quantity | Note |
|:---|:---:|:---|
| AMASS_XT60-M_1x02_P7.20mm_Vertical | 1 | XT60 male, vertical |
| AMASS_XT30UPB-F_1x02_P5.0mm_Vertical | 2 | XT30 female, vertical board mount |
| XT30_22_M_vertical | 3 | XT30 2+2 (power+signal) male, vertical |
| JST_GH_BM02B-GHS-TBT_1x02-1MP_P1.25mm_Vertical | 5 | JST GH 2-pin, 1.25 mm pitch, vertical SMD |
| R_0603_1608Metric | 1 | 0603 SMD resistor, 120 Ω, CAN bus termination |
| Plastic ring (nylon washer, M2.5) | 4 | Insulating plastic ring around each mounting hole |

#### pineapple_v3_base_A (×1)

| Footprint | Quantity | Note |
|:---|:---:|:---|
| AMASS_XT60-M_1x02_P7.20mm_Vertical | 1 | XT60 male, vertical |
| AMASS_XT30UPB-F_1x02_P5.0mm_Vertical | 1 | XT30 female, vertical board mount |
| JST_XH_B2B-XH-A_1x02_P2.50mm_Vertical | 4 | JST XH 2-pin, 2.5 mm pitch, vertical |
| Plastic ring (nylon washer, M2.5) | 4 | Insulating plastic ring around each mounting hole |

#### pineapple_v3_thigh (×2)

| Footprint | Quantity (per board) | Note |
|:---|:---:|:---|
| AMASS_XT30UPB-F_1x02_P5.0mm_Vertical | 1 | XT30 female, vertical board mount |
| AMASS_XT30UPB-M_1x02_P5.0mm_Vertical | 1 | XT30 male, vertical board mount |
| CONN-TH_4P-XT30PW-M | 2 | XT30 2+2 (power+signal) male, horizontal |
| JST_GH_BM02B-GHS-TBT_1x02-1MP_P1.25mm_Vertical | 2 | JST GH 2-pin, 1.25 mm pitch, vertical SMD |
| R_0603_1608Metric | 1 | 0603 SMD resistor, 120 Ω, CAN bus termination |
| Plastic ring (nylon washer, M2.5) | 4 | Insulating plastic ring around each mounting hole |

#### pineapple_v3_arm (×2)

| Footprint | Quantity (per board) | Note |
|:---|:---:|:---|
| XT30_22_M_vertical | 4 | XT30 2+2 (power+signal) male, vertical |
| Plastic ring (nylon washer, M2.5) | 4 | Insulating plastic ring around each mounting hole |

---

## Soldering Tips

1. **The POWER pins (24V, GND) lose heat fast, so heat them with the iron for longer than usual. Check carefully that the solder joint isn't loose or incomplete.**
2. **Always use the plastic ring before putting in the screw. Without it, the screw can scratch the surface and cause a short circuit.**
3. Solder the small parts first, then move to the bigger ones: resistor → GH → XH → horizontal XT30 → vertical XT30 → XT60.
4. Before connecting the battery, use a multimeter to check that 24V and GND are not shorted.

## Full Wiring Diagram

[**Open the wiring diagram**](wiring_diagram.html)
