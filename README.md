# Close Enough?: Modern NY Steinway Fasteners

Screw maps, fastener specs, and bench notes for recent-production New York Steinway & Sons grand pianos by **oh-ha-nahh**—written from real bench work by someone still learning every day.

> **Scope:** Covers two hardware eras:
> - **Phase 1 (8mm hex leg/lyre bolts + action-mounted sostenuto):** Replaced wedge legs with **8mm hex leg/lyre bolts** ([#12](#ref-12)) while keeping legacy screws elsewhere.
> - **Phase 2 (8mm hex leg/lyre bolts + case-mounted sostenuto):** Kept the **8mm leg/lyre bolts** and added up to **5 Pozidriv (`PZ2`) spots** ([#1](#ref-1)–[#5](#ref-5)) plus mixed **SAE/metric hex hardware** ([#6](#ref-6)–[#10](#ref-10)). *(Transition year unconfirmed—share sightings in Discussions!)*
>
> **Disclaimer:** Unofficial community technician bench documentation—not affiliated with Steinway & Sons.
>
> Licensed under the MIT License. If you reference or share these fastener charts elsewhere, please link back to this repository and credit **oh-ha-nahh**.

---

## 🔧 Why "Close Enough?" Matters on Modern NY Steinways

Working on a recent New York Steinway grand means navigating a hybrid hardware ecosystem: traditional American imperial (SAE) screws, European Pozidriv (PZ) recesses, and a mix of **SAE and metric** Allen/Hex socket bolts. Treating mixed standards or mismatched wrench fits as "close enough"—using a standard Phillips bit on a Pozidriv head, or reaching for the wrong SAE vs. metric hex key—quickly strips or rounds out fastener heads and creates headaches down the road.

This repository documents fastener dimensions, thread standards, drive types, 2D blueprints, and 3D models.

---

## ⚠️ Before You Turn a Wrench

- **Pozidriv vs. Phillips:** Never use a standard Phillips bit on a Pozidriv screw head. Look closely at the screw head under good light: **Pozidriv** has four smaller diagonal tick marks positioned between the main cross slots, whereas **Phillips** has only the main cross slots.
- **SAE vs. Metric Hex Keys:** Always match the exact metric or inch hex key to the socket so you do not round out internal corners or socket walls from a sloppy fit.

![Phillips vs. Pozidriv Screw Head Comparison](./images/pozi_vs_phillips.svg?v=2)

---

## 🎹 Fastener & Screw Chart

> **Note:** This chart maps **only the additional and changed fasteners** introduced on modern New York Steinway grands—standard legacy screws carried over unchanged from classic models are omitted. Click any linked **Location** (`#1`–`#10`) for the bench photo, or click any linked **Spec** (`#6`–`#13`) to jump straight to its **2D Blueprint thumbnail & 3D Model** below.

### The Pozidriv (PZ) Spots

*Inspect for 4 faint diagonal tick marks between the main cross slots—do not use a standard Phillips (`PH2`) driver.*

| Ref # | Location | Spec | Tool | Notes |
| :--- | :--- | :--- | :--- | :--- |
| <a id="ref-1"></a>**#1** | [Action stack screws](./images/Ref1.png) | `PZ2` | Pozidriv `PZ2` screwdriver | 200mm shank screwdriver is recommended |
| <a id="ref-2"></a>**#2** | [Key frame rest block screws](./images/Ref2.3.4.png) | `PZ2` | `PZ2` | |
| <a id="ref-3"></a>**#3** | [Una corda return spring screws](./images/Ref2.3.4.png) | `PZ2` | `PZ2` | |
| <a id="ref-4"></a>**#4** | [Damper tray mounting block screws](./images/Ref2.3.4.png) | `PZ2` | `PZ2` | |
| <a id="ref-5"></a>**#5** | [Fallboard brackets to keyblock screws](./images/Ref5.png) | `PZ2` | `PZ2` | |

### Sostenuto & Linkage Hardware

| Ref # | Location | Spec | Tool | Notes |
| :--- | :--- | :--- | :--- | :--- |
| <a id="ref-6"></a>**#6** | [Sostenuto rail to the mounting brackets](./images/Ref6.png) | [`#8-32 × 0.421"` + Washer (SAE)](#cad-6) | **9/64" SAE** hex bit | ASME B18.3 socket cap screw with oversized flat washer |
| <a id="ref-7"></a>**#7** | [Sostenuto foot bracket adjustment bolts (underside of cast iron plate)](./images/Ref7.png) | [`M5 × 0.8 × 9.75 mm` + Lock Washer (Metric)](#cad-7) | **4mm Metric** hex bit | Mounting & regulation. Service manual calls for 5/32", but **4mm** is the exact metric fit (avoids rounding) |
| <a id="ref-8"></a>**#8** | [Upper linkage locknut & turnbuckle](./images/Ref8.9.png) | [`#10-24 UNC` Hex Nut (SAE)](#cad-8) | **3/8" SAE** open-end (std + thin) | Up/down adjustment flats (*Ref #8 pic points to adjustment nut; upper thin nut is locknut*) |
| <a id="ref-9"></a>**#9** | [Lower linkage locknut & lift rod](./images/Ref8.9.png) | [`1/4-28 UNF` Hex Nut (SAE)](#cad-9) | **7/16" SAE** open-end (x2) | Rotational adjustment flats (*upper nut is locknut*) |

### Keyblock Bolts and Adjustment Screws

| Ref # | Location | Spec | Tool | Notes |
| :--- | :--- | :--- | :--- | :--- |
| <a id="ref-10"></a>**#10** | [Keyblock adjustment (Bass / Treble)](./images/Ref10.png) | [`M6 × 1.0 × 15.2 mm` Cone Set Screw (Metric)](#cad-10) | **3mm Metric** long-reach hex driver | Headless ISO 4027 cone-point socket set screw |
| <a id="ref-11"></a>**#11** | Keyblock mounting bolts | [`5/16-18 × 2.00"` Slotted Machine Screw + Washer (SAE)](#cad-11) | **Slotted** screwdriver | Domed slotted fillister head with oversized flat washer |

### Legs and Lyre

| Ref # | Location | Spec | Tool | Notes |
| :--- | :--- | :--- | :--- | :--- |
| <a id="ref-12"></a>**#12** | Legs and Lyre bolts | [`M10 × 1.5 × 49.5 mm` Custom Cap Screw (Metric)](#cad-12) | **8mm Metric** hex key | Service manual lists either 5/16" or 8mm, but **8mm** is the exact metric fit (avoids rounding). **Grade 12.9 Black Oxide** bolt with 7.5 mm bell-tapered tip |

### Underlever & Action Hardware *(Unconfirmed Transition)*

| Ref # | Location | Spec | Tool | Notes |
| :--- | :--- | :--- | :--- | :--- |
| <a id="ref-13"></a>**#13** | Underlever mounts | [`#12 × 3"` (`0.264 × 2.963"`) Flat Head Wood Screw (SAE)](#cad-13) | **PH3** (#3 Phillips) | Observed on case-mounted sostenuto grands; earlier action-mounted sostenuto builds still use classic slotted screws |

---

### 📐 2D / 3D Engineering Blueprints & Models (#6–#13)

*Click any blueprint thumbnail below to view full-size, click **3D Model** to inspect the threaded `.stl` mesh, or click **↑ Chart** to jump back to that row.*

| <a id="cad-6"></a>**#6** · `#8-32 × 0.421"` ([3D Model](./models/8-32_x_0.421_Screw_model.stl) · [↑ Chart](#ref-6)) | <a id="cad-7"></a>**#7** · `M5 × 0.8 × 9.75 mm` ([3D Model](./models/M5x0.8_x_9.75_Screw_model.stl) · [↑ Chart](#ref-7)) |
| :---: | :---: |
| <a href="./drawings/8-32_x_0.421_Screw_drawing.svg"><img src="./drawings/8-32_x_0.421_Screw_drawing.svg" width="420" alt="#8-32 Blueprint"></a> | <a href="./drawings/M5x0.8_x_9.75_Screw_drawing.svg"><img src="./drawings/M5x0.8_x_9.75_Screw_drawing.svg" width="420" alt="M5x0.8 Blueprint"></a> |

| <a id="cad-8"></a>**#8** · `#10-24 UNC` Hex Nut ([3D Model](./models/10-24_UNC_HexNut_model.stl) · [↑ Chart](#ref-8)) | <a id="cad-9"></a>**#9** · `1/4-28 UNF` Hex Nut ([3D Model](./models/1-4-28_UNF_HexNut_model.stl) · [↑ Chart](#ref-9)) |
| :---: | :---: |
| <a href="./drawings/10-24_UNC_HexNut_drawing.svg"><img src="./drawings/10-24_UNC_HexNut_drawing.svg" width="420" alt="10-24 Hex Nut Blueprint"></a> | <a href="./drawings/1-4-28_UNF_HexNut_drawing.svg"><img src="./drawings/1-4-28_UNF_HexNut_drawing.svg" width="420" alt="1/4-28 Hex Nut Blueprint"></a> |

| <a id="cad-10"></a>**#10** · `M6 × 1.0 × 15.2 mm` Set Screw ([3D Model](./models/M6x1.0_x_15.2_ConePointSetScrew_model.stl) · [↑ Chart](#ref-10)) | <a id="cad-11"></a>**#11** · `5/16-18 × 2.00"` Slotted ([3D Model](./models/5-16-18_x_2in_SlottedMachineScrew_model.stl) · [↑ Chart](#ref-11)) |
| :---: | :---: |
| <a href="./drawings/M6x1.0_x_15.2_ConePointSetScrew_drawing.svg"><img src="./drawings/M6x1.0_x_15.2_ConePointSetScrew_drawing.svg" width="420" alt="M6x1.0 Set Screw Blueprint"></a> | <a href="./drawings/5-16-18_x_2in_SlottedMachineScrew_drawing.svg"><img src="./drawings/5-16-18_x_2in_SlottedMachineScrew_drawing.svg" width="420" alt="5/16-18 Slotted Screw Blueprint"></a> |

| <a id="cad-12"></a>**#12** · `M10 × 1.5 × 49.5 mm` Cap Screw ([3D Model](./models/M10x1.5_x_49.5_CapScrew_model.stl) · [↑ Chart](#ref-12)) | <a id="cad-13"></a>**#13** · `#12 × 3"` Wood Screw ([3D Model](./models/No12_x_3in_PhillipsWoodScrew_model.stl) · [↑ Chart](#ref-13)) |
| :---: | :---: |
| <a href="./drawings/M10x1.5_x_49.5_CapScrew_drawing.svg"><img src="./drawings/M10x1.5_x_49.5_CapScrew_drawing.svg" width="420" alt="M10x1.5 Cap Screw Blueprint"></a> | <a href="./drawings/No12_x_3in_PhillipsWoodScrew_drawing.svg"><img src="./drawings/No12_x_3in_PhillipsWoodScrew_drawing.svg" width="420" alt="No. 12 Wood Screw Blueprint"></a> |

---

## 🛠 Additional Tools Needed for Modern NY Steinway Grands

*Click any `[#ref]` link below to jump back to that fastener's photo and specs.*

### Phase 1 (8mm Hex Leg/Lyre Bolts + Action-Mounted Sostenuto)
- **Metric `8mm` hex key** ([#12](#ref-12)) — [McMaster 7389A27](https://mcmaster.com) with a 1/4" hex bit driver if torque is enough to tighten/loosen them reasonably; otherwise get [McMaster 6958A17](https://mcmaster.com)

### Phase 2 (8mm Hex Leg/Lyre Bolts + Case-Mounted Sostenuto)
- **Pozidriv `PZ2` screwdriver** ([#1](#ref-1)–[#5](#ref-5)) — [Wera 05009317001](https://amazon.com)
- **Imperial (SAE) `9/64"` hex bit** ([#6](#ref-6)) — [McMaster 8526A65](https://mcmaster.com)
- **Metric `4mm` hex bit** ([#7](#ref-7)) — [McMaster 7389A24](https://mcmaster.com)
- **Metric `3mm` long-reach hex screwdriver** ([#10](#ref-10)) — [Wera 05023110001](https://amazon.com)
- **Metric `8mm` hex bit** ([#12](#ref-12)) — See **Phase 1**
- **Open-end `3/8"` wrenches** — standard (x1) + thin-walled (x1) ([#8](#ref-8)) — [Capri thin 3/8x7/16](https://amazon.com) + adjustable wrench
- **Open-end `7/16"` wrenches** — standard (x2) ([#9](#ref-9)) — *tool combination above covers this as well*
- **Slotted screwdriver** ([#11](#ref-11))
- **Phillips `PH3` bit/screwdriver** ([#13](#ref-13))

---

## 🗓️ Weekly Bench Notes & Updates








# Close Enough?: Modern NY Steinway Fasteners

Screw maps, fastener specs, and bench notes for recent-production New York Steinway & Sons grand pianos by **oh-ha-nahh**—written from real bench work by someone still learning every day.

> **Scope:** Covers two hardware eras:
> - **Phase 1 (8mm hex leg/lyre bolts + action-mounted sostenuto):** Replaced wedge legs with **8mm hex leg/lyre bolts** ([#12](#ref-12)) while keeping legacy screws elsewhere.
> - **Phase 2 (8mm hex leg/lyre bolts + case-mounted sostenuto):** Kept the **8mm leg/lyre bolts** and added up to **5 Pozidriv (`PZ2`) spots** ([#1](#ref-1)–[#5](#ref-5)) plus mixed **SAE/metric hex hardware** ([#6](#ref-6)–[#10](#ref-10)). *(Transition year unconfirmed—share sightings in Discussions!)*
>
> **Disclaimer:** Unofficial community technician bench documentation—not affiliated with Steinway & Sons.
>
> Licensed under the MIT License. If you reference or share these fastener charts elsewhere, please link back to this repository and credit **oh-ha-nahh**.

---

## 🔧 Why "Close Enough?" Matters on Modern NY Steinways

Working on a recent New York Steinway grand means navigating a hybrid hardware ecosystem: traditional American imperial (SAE) screws, European Pozidriv (PZ) recesses, and a mix of **SAE and metric** Allen/Hex socket bolts. Treating mixed standards or mismatched wrench fits as "close enough"—using a standard Phillips bit on a Pozidriv head, or reaching for the wrong SAE vs. metric hex key—quickly strips or rounds out fastener heads and creates headaches down the road.

This repository documents fastener dimensions, thread standards, drive types, 2D blueprints, and 3D models.

---

## ⚠️ Before You Turn a Wrench

- **Pozidriv vs. Phillips:** Never use a standard Phillips bit on a Pozidriv screw head. Look closely at the screw head under good light: **Pozidriv** has four smaller diagonal tick marks positioned between the main cross slots, whereas **Phillips** has only the main cross slots.
- **SAE vs. Metric Hex Keys:** Always match the exact metric or inch hex key to the socket so you do not round out internal corners or socket walls from a sloppy fit.

![Phillips vs. Pozidriv Screw Head Comparison](./images/pozi_vs_phillips.svg?v=2)


---

## 🎹 Fastener & Screw Chart

> **Note:** This chart maps **only the additional and changed fasteners** introduced on modern New York Steinway grands—standard legacy screws carried over unchanged from classic models are omitted. Click any linked **Location** (`#1`–`#10`) to view the bench photo, or scroll down to [**2D / 3D Engineering Blueprints & Models**](#-2d--3d-engineering-blueprints--models-613) for dimensioned drawings and interactive 3D meshes.

### The Pozidriv (PZ) Spots

*Inspect for 4 faint diagonal tick marks between the main cross slots—do not use a standard Phillips (`PH2`) driver.*

| Ref # | Location | Spec | Tool | Notes |
| :--- | :--- | :--- | :--- | :--- |
| <a id="ref-1"></a>**#1** | [Action stack screws](./images/Ref1.png) | `PZ2` | Pozidriv `PZ2` screwdriver | 200mm shank screwdriver is recommended |
| <a id="ref-2"></a>**#2** | [Key frame rest block screws](./images/Ref2.3.4.png) | `PZ2` | `PZ2` | |
| <a id="ref-3"></a>**#3** | [Una corda return spring screws](./images/Ref2.3.4.png) | `PZ2` | `PZ2` | |
| <a id="ref-4"></a>**#4** | [Damper tray mounting block screws](./images/Ref2.3.4.png) | `PZ2` | `PZ2` | |
| <a id="ref-5"></a>**#5** | [Fallboard brackets to keyblock screws](./images/Ref5.png) | `PZ2` | `PZ2` | |

### Sostenuto & Linkage Hardware

| Ref # | Location | Spec | Tool | Notes |
| :--- | :--- | :--- | :--- | :--- |
| <a id="ref-6"></a>**#6** | [Sostenuto rail to the mounting brackets](./images/Ref6.png) | `#8-32 × 0.421"` + Washer (SAE) | **9/64" SAE** hex bit | ASME B18.3 socket cap screw with oversized flat washer |
| <a id="ref-7"></a>**#7** | [Sostenuto foot bracket adjustment bolts (underside of cast iron plate)](./images/Ref7.png) | `M5 × 0.8 × 9.75 mm` + Lock Washer (Metric) | **4mm Metric** hex bit | Mounting & regulation. Service manual calls for 5/32", but **4mm** is the exact metric fit (avoids rounding) |
| <a id="ref-8"></a>**#8** | [Upper linkage locknut & turnbuckle](./images/Ref8.9.png) | `#10-24 UNC` Hex Nut (SAE) | **3/8" SAE** open-end (std + thin) | Up/down adjustment flats (*Ref #8 pic points to adjustment nut; upper thin nut is locknut*) |
| <a id="ref-9"></a>**#9** | [Lower linkage locknut & lift rod](./images/Ref8.9.png) | `1/4-28 UNF` Hex Nut (SAE) | **7/16" SAE** open-end (x2) | Rotational adjustment flats (*upper nut is locknut*) |

### Keyblock Bolts and Adjustment Screws

| Ref # | Location | Spec | Tool | Notes |
| :--- | :--- | :--- | :--- | :--- |
| <a id="ref-10"></a>**#10** | [Keyblock adjustment (Bass / Treble)](./images/Ref10.png) | `M6 × 1.0 × 15.2 mm` Cone Set Screw (Metric) | **3mm Metric** long-reach hex driver | Headless ISO 4027 cone-point socket set screw |
| <a id="ref-11"></a>**#11** | Keyblock mounting bolts | `5/16-18 × 2.00"` Slotted Machine Screw + Washer (SAE) | **Slotted** screwdriver | Domed slotted fillister head with oversized flat washer |

### Legs and Lyre

| Ref # | Location | Spec | Tool | Notes |
| :--- | :--- | :--- | :--- | :--- |
| <a id="ref-12"></a>**#12** | Legs and Lyre bolts | `M10 × 1.5 × 49.5 mm` Custom Cap Screw (Metric) | **8mm Metric** hex key | Service manual lists either 5/16" or 8mm, but **8mm** is the exact metric fit (avoids rounding). **Grade 12.9 Black Oxide** bolt with 7.5 mm bell-tapered tip |

### Underlever & Action Hardware *(Unconfirmed Transition)*

| Ref # | Location | Spec | Tool | Notes |
| :--- | :--- | :--- | :--- | :--- |
| <a id="ref-13"></a>**#13** | Underlever mounts | `#12 × 3"` (`0.264 × 2.963"`) Flat Head Wood Screw (SAE) | **PH3** (#3 Phillips) | Observed on case-mounted sostenuto grands; earlier action-mounted sostenuto builds still use classic slotted screws |

---

### 📐 2D / 3D Engineering Blueprints & Models (#6–#13)

*Click any blueprint thumbnail below to view full-size, or click **3D Model** to inspect the threaded `.stl` mesh.*

| **#6** · `#8-32 × 0.421"` ([3D Model](./models/8-32_x_0.421_Screw_model.stl)) | **#7** · `M5 × 0.8 × 9.75 mm` ([3D Model](./models/M5x0.8_x_9.75_Screw_model.stl)) |
| :---: | :---: |
| <a href="./drawings/8-32_x_0.421_Screw_drawing.svg"><img src="./drawings/8-32_x_0.421_Screw_drawing.svg" width="420" alt="#8-32 Blueprint"></a> | <a href="./drawings/M5x0.8_x_9.75_Screw_drawing.svg"><img src="./drawings/M5x0.8_x_9.75_Screw_drawing.svg" width="420" alt="M5x0.8 Blueprint"></a> |

| **#8** · `#10-24 UNC` Hex Nut ([3D Model](./models/10-24_UNC_HexNut_model.stl)) | **#9** · `1/4-28 UNF` Hex Nut ([3D Model](./models/1-4-28_UNF_HexNut_model.stl)) |
| :---: | :---: |
| <a href="./drawings/10-24_UNC_HexNut_drawing.svg"><img src="./drawings/10-24_UNC_HexNut_drawing.svg" width="420" alt="10-24 Hex Nut Blueprint"></a> | <a href="./drawings/1-4-28_UNF_HexNut_drawing.svg"><img src="./drawings/1-4-28_UNF_HexNut_drawing.svg" width="420" alt="1/4-28 Hex Nut Blueprint"></a> |

| **#10** · `M6 × 1.0 × 15.2 mm` Set Screw ([3D Model](./models/M6x1.0_x_15.2_ConePointSetScrew_model.stl)) | **#11** · `5/16-18 × 2.00"` Slotted ([3D Model](./models/5-16-18_x_2in_SlottedMachineScrew_model.stl)) |
| :---: | :---: |
| <a href="./drawings/M6x1.0_x_15.2_ConePointSetScrew_drawing.svg"><img src="./drawings/M6x1.0_x_15.2_ConePointSetScrew_drawing.svg" width="420" alt="M6x1.0 Set Screw Blueprint"></a> | <a href="./drawings/5-16-18_x_2in_SlottedMachineScrew_drawing.svg"><img src="./drawings/5-16-18_x_2in_SlottedMachineScrew_drawing.svg" width="420" alt="5/16-18 Slotted Screw Blueprint"></a> |

| **#12** · `M10 × 1.5 × 49.5 mm` Cap Screw ([3D Model](./models/M10x1.5_x_49.5_CapScrew_model.stl)) | **#13** · `#12 × 3"` Wood Screw ([3D Model](./models/No12_x_3in_PhillipsWoodScrew_model.stl)) |
| :---: | :---: |
| <a href="./drawings/M10x1.5_x_49.5_CapScrew_drawing.svg"><img src="./drawings/M10x1.5_x_49.5_CapScrew_drawing.svg" width="420" alt="M10x1.5 Cap Screw Blueprint"></a> | <a href="./drawings/No12_x_3in_PhillipsWoodScrew_drawing.svg"><img src="./drawings/No12_x_3in_PhillipsWoodScrew_drawing.svg" width="420" alt="No. 12 Wood Screw Blueprint"></a> |

---

## 🛠 Additional Tools Needed for Modern NY Steinway Grands

*Click any `[#ref]` link below to jump back to that fastener's photo and specs.*

### Phase 1 (8mm Hex Leg/Lyre Bolts + Action-Mounted Sostenuto)
- **Metric `8mm` hex key** ([#12](#ref-12)) — [McMaster 7389A27](https://mcmaster.com) with a 1/4" hex bit driver if torque is enough to tighten/loosen them reasonably; otherwise get [McMaster 6958A17](https://mcmaster.com)

### Phase 2 (8mm Hex Leg/Lyre Bolts + Case-Mounted Sostenuto)
- **Pozidriv `PZ2` screwdriver** ([#1](#ref-1)–[#5](#ref-5)) — [Wera 05009317001](https://amazon.com)
- **Imperial (SAE) `9/64"` hex bit** ([#6](#ref-6)) — [McMaster 8526A65](https://mcmaster.com)
- **Metric `4mm` hex bit** ([#7](#ref-7)) — [McMaster 7389A24](https://mcmaster.com)
- **Metric `3mm` long-reach hex screwdriver** ([#10](#ref-10)) — [Wera 05023110001](https://amazon.com)
- **Metric `8mm` hex bit** ([#12](#ref-12)) — See **Phase 1**
- **Open-end `3/8"` wrenches** — standard (x1) + thin-walled (x1) ([#8](#ref-8)) — [Capri thin 3/8x7/16](https://amazon.com) + adjustable wrench
- **Open-end `7/16"` wrenches** — standard (x2) ([#9](#ref-9)) — *tool combination above covers this as well*
- **Slotted screwdriver** ([#11](#ref-11))
- **Phillips `PH3` bit/screwdriver** ([#13](#ref-13))

---

## 🗓️ Weekly Bench Notes & Updates

- **2026-12-18:** Initialized `modern-ny-steinway-fasteners` fastener archive for recent-production New York Steinway & Sons grand pianos.








