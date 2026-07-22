# Pineapple V3 Robot PCB — Basic

Basic (simplified) version of the Pineapple V3 robot PCBs. The leg IMU is simplified, so this build drops the separate calf board and uses fewer signal headers than the full version. Four boards total: `base`, `base_A`, `thigh`, and `arm`. Each board has its own folder containing the `.kicad_pcb`, `.kicad_sch`, and project files.

Exported Gerber files (ready for fabrication) are in the [`Gerbers/`](Gerbers) folder — one `_gbr.zip` per board.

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

| Footprint | Quantity | Note |
|:---|:---:|:---|
| AMASS_XT60-M_1x02_P7.20mm_Vertical | 2 | XT60 male, vertical |
| AMASS_XT30UPB-F_1x02_P5.0mm_Vertical | 5 | XT30 female, vertical board mount |
| AMASS_XT30UPB-M_1x02_P5.0mm_Vertical | 2 | XT30 male, vertical board mount |
| XT30_22_M_vertical | 11 | XT30 2+2 (power+signal) male, vertical |
| CONN-TH_4P-XT30PW-M | 4 | XT30 2+2 (power+signal) male, horizontal |

**JST XH2.5 connector**

| Footprint | Quantity | Note |
|:---|:---:|:---|
| JST_XH_B2B-XH-A_1x02_P2.50mm_Vertical | 4 | JST XH 2-pin, 2.5 mm pitch, vertical |

**JST GH1.25 Header**

| Footprint | Quantity | Note |
|:---|:---:|:---|
| JST_GH_BM02B-GHS-TBT_1x02-1MP_P1.25mm_Vertical | 9 | JST GH 2-pin, 1.25 mm pitch, vertical SMD |

**0603 SMD Resistor**

| Footprint | Quantity | Note |
|:---|:---:|:---|
| R_0603_1608Metric | 3 | 0603 SMD resistor, 120 Ω, CAN bus termination |

**Mounting hardware**

| Footprint | Quantity | Note |
|:---|:---:|:---|
| MountingHole_2.7mm_M2.5 | 24 | 2.7 mm hole for M2.5 screw |
| Plastic ring (nylon washer, M2.5) | 24 | Insulating plastic ring around each mounting hole |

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
| MountingHole_2.7mm_M2.5 | 4 | 2.7 mm hole for M2.5 screw |
| Plastic ring (nylon washer, M2.5) | 4 | Insulating plastic ring around each mounting hole |

#### pineapple_v3_base_A (×1)

| Footprint | Quantity | Note |
|:---|:---:|:---|
| AMASS_XT60-M_1x02_P7.20mm_Vertical | 1 | XT60 male, vertical |
| AMASS_XT30UPB-F_1x02_P5.0mm_Vertical | 1 | XT30 female, vertical board mount |
| JST_XH_B2B-XH-A_1x02_P2.50mm_Vertical | 4 | JST XH 2-pin, 2.5 mm pitch, vertical |
| MountingHole_2.7mm_M2.5 | 4 | 2.7 mm hole for M2.5 screw |
| Plastic ring (nylon washer, M2.5) | 4 | Insulating plastic ring around each mounting hole |

#### pineapple_v3_thigh (×2)

| Footprint | Quantity (per board) | Note |
|:---|:---:|:---|
| AMASS_XT30UPB-F_1x02_P5.0mm_Vertical | 1 | XT30 female, vertical board mount |
| AMASS_XT30UPB-M_1x02_P5.0mm_Vertical | 1 | XT30 male, vertical board mount |
| CONN-TH_4P-XT30PW-M | 2 | XT30 2+2 (power+signal) male, horizontal |
| JST_GH_BM02B-GHS-TBT_1x02-1MP_P1.25mm_Vertical | 2 | JST GH 2-pin, 1.25 mm pitch, vertical SMD |
| R_0603_1608Metric | 1 | 0603 SMD resistor, 120 Ω, CAN bus termination |
| MountingHole_2.7mm_M2.5 | 4 | 2.7 mm hole for M2.5 screw |
| Plastic ring (nylon washer, M2.5) | 4 | Insulating plastic ring around each mounting hole |

#### pineapple_v3_arm (×2)

| Footprint | Quantity (per board) | Note |
|:---|:---:|:---|
| XT30_22_M_vertical | 4 | XT30 2+2 (power+signal) male, vertical |
| MountingHole_2.7mm_M2.5 | 4 | 2.7 mm hole for M2.5 screw |
| Plastic ring (nylon washer, M2.5) | 4 | Insulating plastic ring around each mounting hole |
