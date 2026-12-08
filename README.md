# Kirision Open PCB Connector 3D STEP & Reflow Thermal Library

Production-grade, watertight **3D STEP CAD models**, **2D engineering PDFs**, and **lead-free reflow thermal lab data** for standard **2.54 mm**, **2.00 mm**, and **1.27 mm** board-to-board PCB connectors (Pin Headers, Female Headers, and IDC Shrouded Box Headers).

Maintained by **[Kirision Electronics](https://kirision.com/)** (ISO 9001:2015 Certified OEM/ODM Connector & Wire Harness Factory, Cert. No. `51825Q11047R0`, Dongguan, China). All CAD files are free to use in **KiCad, Altium Designer, SolidWorks, Autodesk Fusion, and FreeCAD** for PCB mechanical clearance and enclosure checks.

---

## 1. Free 3D STEP Models & 2D Engineering Drawings

| # | Pitch | Connector Type | Ref. Pin Count | Mounting | Current | 3D STEP File | 2D PDF | Full Specs & Custom Pin Counts |
| :-: | :-: | :--- | :-: | :--- | :-: | :--- | :--- | :--- |
| 01 | 2.54 mm | Dual-Row Right-Angle Pin Header | 2x8P | 90 deg DIP | 3.0 A | [STEP](step/Kirision_PH254_2x8P_RA90_DIP.step) | [PDF](pdfs/Kirision_PH254_2x8P_RA90_DIP_2D_Drawing.pdf) | [2.54mm Right-Angle Pin Header](https://kirision.com/products/dual-row-right-angle-pin-header-0145ee/) |
| 02 | 2.54 mm | Elevated Shrouded IDC Box Header (H=26.54 mm) | 2x11P | Vertical DIP | 3.0 A | [STEP](step/Kirision_BH254_2x11P_Elevated_H26.54_DIP.step) | [PDF](pdfs/Kirision_BH254_2x11P_Elevated_H26.54_DIP_2D_Drawing.pdf) | [2.54mm Elevated Box Header](https://kirision.com/products/2-54mm-elevated-shrouded-box-header-dip/) |
| 03 | 2.54 mm | Quad-Row (4-Row) Straight Pin Header | 4x8P | Vertical DIP | 3.0 A | [STEP](step/Kirision_PH254_4x8P_Quad_Row_DIP.step) | [PDF](pdfs/Kirision_PH254_4x8P_Quad_Row_DIP_2D_Drawing.pdf) | [2.54mm Quad-Row Pin Header](https://kirision.com/products/2-54mm-quad-row-straight-pin-header/) |
| 04 | 2.54 mm | Single-Row Staggered Vertical SMT Pin Header | 1x8P | Staggered SMT | 3.0 A | [STEP](step/Kirision_PH254_1x8P_Staggered_SMT.step) | [PDF](pdfs/Kirision_PH254_1x8P_Staggered_SMT_2D_Drawing.pdf) | [2.54mm Staggered SMT Pin Header](https://kirision.com/products/single-row-staggered-smt-pin-header-f77631/) |
| 05 | 2.54 mm | Dual-Row Straight IDC Box Header (H=9.0 mm, HE10/FRC) | 2x10P | Vertical DIP | 3.0 A | [STEP](step/Kirision_BH254_2x10P_Straight_H9.0_DIP.step) | [Request 24h](https://kirision.com/products/2-54mm-pitch-straight-dip-dual-row-box-header/) | [2.54mm Straight DIP Box Header](https://kirision.com/products/2-54mm-pitch-straight-dip-dual-row-box-header/) |
| 06 | 2.54 mm | Dual-Row Straight Female Header Socket (H=8.5 mm) | 2x8P | Vertical DIP | 3.0 A | [STEP](step/Kirision_FH254_2x8P_H8.5_DIP.step) | [PDF](pdfs/Kirision_FH254_2x8P_H8.5_DIP_2D_Drawing.pdf) | [2.54mm Dual-Row Female Header](https://kirision.com/products/dual-row-straight-female-header-b2b2a9/) |
| 07 | 2.54 mm | Dual-Row SMT Shrouded IDC Box Header (H=9.15 mm) | 2x10P | Vertical SMT | 3.0 A | [STEP](step/Kirision_BH254_2x10P_SMT_H9.15.step) | [Request 24h](https://kirision.com/products/smt-box-header-7ff764/) | [2.54mm SMT IDC Box Header](https://kirision.com/products/smt-box-header-7ff764/) |
| 08 | 2.00 mm | Dual-Row SMT Shrouded Box Header (H=6.1 mm) | 2x10P | Vertical SMT | 2.0 A | [STEP](step/Kirision_BH200_2x10P_SMT_H6.1.step) | [PDF](pdfs/Kirision_BH200_2x10P_SMT_H6.1_2D_Drawing.pdf) | [2.00mm SMT Box Header](https://kirision.com/products/smt-shrouded-header-46acdb/) |
| 09 | 1.27 mm | Dual-Row Vertical SMT Pin Header (Cortex/SWD, H=1.0 mm) | 2x10P | Vertical SMT | 1.0 A | [STEP](step/Kirision_PH127_2x10P_VertSMT_H1.0.step) | [PDF](pdfs/Kirision_PH127_2x10P_VertSMT_H1.0_2D_Drawing.pdf) | [1.27mm Dual-Row SMT Pin Header](https://kirision.com/products/dual-row-smt-pin-header-a949ee/) |
| 10 | 2.00 mm | Single-Row Straight Pin Header (L=8.7 mm) | 1x8P | Vertical DIP | 2.0 A | [STEP](step/Kirision_PH200_1x8P_Straight_L8.7_DIP.step) | [PDF](pdfs/Kirision_PH200_1x8P_Straight_L8.7_DIP_2D_Drawing.pdf) | [All Kirision Pin Headers](https://kirision.com/product-category/pin-header/) |

**Shared Electrical & Mechanical Baseline**:
- Dielectric Withstanding Voltage: `500 V AC / 1 min`
- Contact Resistance: `20 mOhm Max` | Insulation Resistance: `1,000 MOhm Min`
- Operating Temperature: `-40 C to +105 C`
- Default High-Temp Housing (DIP & SMT): `PA6T + 30% GF, UL94 V-0 (260 C lead-free reflow, 10 s)`; `PA9T` and wave-solder `PBT (230 C)` also available.
- Recommended PCB Plated Through-Hole (DIP): `1.02 mm +/-0.05 mm` for 2.54 mm (`SQ 0.64 mm`), `0.80 mm +/-0.05 mm` for 2.00 mm (`SQ 0.50 mm`), `0.65 mm +/-0.05 mm` for 1.27 mm (`SQ 0.40 mm`).

---

## 2. Real Shop-Floor Thermal Reference: PBT vs PA6T vs PA9T in Lead-Free Reflow

One of the most frequent PCB assembly failures we see from EMS lines is sending standard **PBT** box headers (rated for 230 C wave soldering only) through a **250-260 C lead-free reflow** oven.

![Melted 2.54mm 2x8P PBT IDC box header beside intact high-temp header after lead-free reflow](images/kirision-pbt-idc-box-header-melted-reflow-case.webp)

*Field case from an LED control board assembly: the 2.54 mm 2x8P PBT box header slumped during lead-free reflow and distorted the center keying slot, while the adjacent high-temp header remained intact.*

### Direct Molten Solder-Pot Stress Benchmark (Dongguan Lab, Unbaked 2.54 mm Housings, Sn99.3Cu0.7 Bath)

| Housing Resin | Typical Process | 265 C Direct Contact | 274 C Direct Contact | 280 C Direct Contact | Engineering Takeaway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PBT + 30% GF** | Wave Solder (230-245 C, 3-5 s) | Softens <= 3 s | Melts immediately | Melts immediately | Strictly wave/hand solder only; never run through lead-free reflow |
| **PA6T + 30% GF** | Lead-Free Reflow (260 C, 10 s) | Clean 10 s (blisters 15 s) | Clean 5 s (blisters 10 s) | Blisters < 5 s | Reliable default for standard single-pass lead-free SMT & pin-in-paste |
| **PA9T + 30% GF** | High-Margin / Double-Sided Reflow | Clean 10 s | Clean 5 s (softens 15 s) | Clean 3 s (blisters 5 s) | Lower moisture absorption for double-sided reflow lines |

![Kirision Dongguan Lab 2.54mm Female Header Solder-Pot Thermal Test](images/kirision-2-54mm-female-header-solder-pot-thermal-test.webp)

Read the full thermal engineering breakdown and reflow profile checklist: **[SMT Pin & Female Header Reflow Thermal Guide](https://kirision.com/news/blog/smt-pin-female-header-reflow-thermal-guide/)**.

---

## 3. Additional Engineering Guides & Custom OEM Support

- [IDC Box Header & Shrouded Header Selection Guide (HE10 / FRC)](https://kirision.com/news/blog/idc-box-header-shrouded-header-guide/)
- [Straight vs Right-Angle Pin Header Selection Guide](https://kirision.com/news/blog/right-angle-vs-straight-pin-header/)
- [Custom Wire Harness RFQ & Drawing Checklist](https://kirision.com/news/blog/custom-wire-harness-rfq-drawing-checklist/)
- Browse Full Catalog: [Pin Headers](https://kirision.com/product-category/pin-header/) | [Female Headers](https://kirision.com/product-category/female-header/) | [Box Headers](https://kirision.com/product-category/box-header/) | [Cable Assemblies](https://kirision.com/product-category/cable-assemblies/)

Need a custom pin count, extended board-to-board stack height, selective gold plating, or a 24-hour 2D/3D STEP model? Contact **sales@kirision.com** or visit **[kirision.com](https://kirision.com/)**.
