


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

![Phillips vs. Pozidriv Screw Head Comparison](./images/pozi.png)

---

## 🎹 Fastener & Screw Chart

> **Note:** This chart maps **only the additional and changed fasteners** introduced on modern New York Steinway grands—standard legacy screws carried over unchanged from classic models are omitted. Click **2D Blueprint** for dimensioned `.svg` drawings or **3D Model** to inspect `.stl` files in GitHub's interactive 3D viewer.

### The Pozidriv (PZ) Spots

*Inspect for 4 faint diagonal tick marks between the main cross slots—do not use a standard Phillips (`PH2`) driver.*

| Ref # | Location | Spec | Tool | Notes |
| :--- | :--- | :--- | :--- | :--- |
| <a id="ref-1"></a>[**#1**](./images/Ref1.png) | Action stack screws | `PZ2` | Pozidriv `PZ2` screwdriver | 200mm shank screwdriver is recommended |
| <a id="ref-2"></a>[**#2**](./images/Ref2.3.4.png) | Key frame rest block screws | `PZ2` | `PZ2` | |
| <a id="ref-3"></a>[**#3**](./images/Ref2.3.4.png) | Una corda return spring screws | `PZ2` | `PZ2` | |
| <a id="ref-4"></a>[**#4**](./images/Ref2.3.4.png) | Damper tray mounting block screws | `PZ2` | `PZ2` | |
| <a id="ref-5"></a>[**#5**](./images/Ref5.png) | Fallboard brackets to keyblock screws | `PZ2` | `PZ2` | |

### Sostenuto & Linkage Hardware

| Ref # | Location | Spec | Tool | 2D / 3D CAD | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <a id="ref-6"></a>[**#6**](./images/Ref6.png) | Sostenuto rail to the mounting brackets | `#8-32 × 0.421"` + Washer (SAE) | **9/64" SAE** hex bit | [2D Blueprint](./drawings/8-32_x_0.421_drawing.svg) · [3D Model](./models/8-32_x_0.421.stl) | ASME B18.3 socket cap screw with oversized flat washer |
| <a id="ref-7"></a>[**#7**](./images/Ref7.png) | Sostenuto foot bracket adjustment bolts (underside of cast iron plate) | `M5 × 0.8 × 9.75 mm` + Lock Washer (Metric) | **4mm Metric** hex bit | [2D Blueprint](./drawings/M5x0.8_x_9.75_drawing.svg) · [3D Model](./models/M5x0.8_x_9.stl) | Mounting & regulation. Service manual calls for 5/32", but **4mm** is the exact metric fit (avoids rounding) |
| <a id="ref-8"></a>[**#8**](./images/Ref8.9.png) | Upper linkage locknut & turnbuckle | `#10-24 UNC` Hex Nut (SAE) | **3/8" SAE** open-end (std + thin) | [2D Blueprint](./drawings/10-24_UNC_HexNut_drawing.svg) · [3D Model](./models/10-24_UNC_HexNut.stl) | Up/down adjustment flats (*Ref #8 pic points to adjustment nut; upper thin nut is locknut*) |
| <a id="ref-9"></a>[**#9**](./images/Ref8.9.png) | Lower linkage locknut & lift rod | `1/4-28 UNF` Hex Nut (SAE) | **7/16" SAE** open-end (x2) | [2D Blueprint](./drawings/1-4-28_UNF_HexNut_drawing.svg) · [3D Model](./models/1-4-28_UNF_HexNut.stl) | Rotational adjustment flats (*upper nut is locknut*) |

### Keyblock Bolts and Adjustment Screws

| Ref # | Location | Spec | Tool | 2D / 3D CAD | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <a id="ref-10"></a>[**#10**](./images/Ref10.png) | Keyblock adjustment (Bass / Treble) | `M6 × 1.0 × 15.2 mm` Cone Set Screw (Metric) | **3mm Metric** long-reach hex driver | [2D Blueprint](./drawings/M6x1.0_x_15.2_drawing.svg) · [3D Model](./models/M6x1.0_x_15.2.stl) | Headless ISO 4027 cone-point socket set screw |
| <a id="ref-11"></a>**#11** | Keyblock mounting bolts | `5/16-18 × 2.00"` Slotted Machine Screw + Washer (SAE) | **Slotted** screwdriver | [2D Blueprint](./drawings/5-16-18_x_2in_drawing.svg) · [3D Model](./models/5-16-18_x_50.8mm.stl) | Domed slotted fillister head with oversized flat washer |

### Legs and Lyre

| Ref # | Location | Spec | Tool | 2D / 3D CAD | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <a id="ref-12"></a>**#12** | Legs and Lyre bolts | `M10 × 1.5 × 49.5 mm` Custom Cap Screw (Metric) | **8mm Metric** hex key | [2D Blueprint](./drawings/M10x1.5_x_49.5_drawing.svg) · [3D Model](./models/M10x1.5_x_49.5.stl) | Service manual lists either 5/16" or 8mm, but **8mm** is the exact metric fit (avoids rounding). **Grade 12.9 Black Oxide** bolt with 7.5 mm bell-tapered tip |

### Underlever & Action Hardware *(Unconfirmed Transition)*

| Ref # | Location | Spec | Tool | 2D / 3D CAD | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <a id="ref-13"></a>**#13** | Underlever mounts | `#12 × 3"` (`0.264 × 2.963"`) Flat Head Wood Screw (SAE) | **PH3** (#3 Phillips) | [2D Blueprint](./drawings/Phillips_No12_x_3in_drawing.svg) · [3D Model](./models/PhillipsWoodScrew_6.71x75.25mm.stl) | Observed on case-mounted sostenuto grands; earlier action-mounted sostenuto builds still use classic slotted screws |

---

## 🛠 Additional Tools Needed for Modern NY Steinway Grands

*Click any `[#ref]` link below to jump back to that fastener's photo, 2D blueprint, and 3D model.*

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
- **2026-12-28:** Added dimensioned 2D `.svg` engineering blueprints (`./drawings/`) and threaded 3D `.stl` CAD models (`./models/`) for `#6`–`#13`, added Keyblock mounting bolts (`#11`), and reordered the guide so the Fastener & Screw Chart precedes the Additional Tools list.

---

## 💬 Contribute a Screw Measurement

Have a verified thread gauge reading, caliper length, or PH/PZ/Allen revision note for a recent NY Steinway grand? Drop it in the [**Discussions**](https://github.com) tab!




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

![Phillips vs. Pozidriv Screw Head Comparison](./images/pozi.png)

---

## 🎹 Fastener & Screw Chart

> **Note:** This chart maps **only the additional and changed fasteners** introduced on modern New York Steinway grands—standard legacy screws carried over unchanged from classic models are omitted. Click **2D Blueprint** for dimensioned `.svg` drawings or **3D Model** to inspect `.stl` files in GitHub's interactive 3D viewer.

### The Pozidriv (PZ) Spots

*Inspect for 4 faint diagonal tick marks between the main cross slots—do not use a standard Phillips (`PH2`) driver.*

| Ref # | Location | Spec | Tool | Notes |
| :--- | :--- | :--- | :--- | :--- |
| <a id="ref-1"></a>[**#1**](./images/Ref1.png) | Action stack screws | `PZ2` | Pozidriv `PZ2` screwdriver | 200mm shank screwdriver is recommended |
| <a id="ref-2"></a>[**#2**](./images/Ref2.3.4.png) | Key frame rest block screws | `PZ2` | `PZ2` | |
| <a id="ref-3"></a>[**#3**](./images/Ref2.3.4.png) | Una corda return spring screws | `PZ2` | `PZ2` | |
| <a id="ref-4"></a>[**#4**](./images/Ref2.3.4.png) | Damper tray mounting block screws | `PZ2` | `PZ2` | |
| <a id="ref-5"></a>[**#5**](./images/Ref5.png) | Fallboard brackets to keyblock screws | `PZ2` | `PZ2` | |

### Sostenuto & Linkage Hardware

| Ref # | Location | Spec | Tool | 2D / 3D CAD | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <a id="ref-6"></a>[**#6**](./images/Ref6.png) | Sostenuto rail to the mounting brackets | `#8-32 × 0.421"` + Washer (SAE) | **9/64" SAE** hex bit | [2D Blueprint](./drawings/8-32_x_0.421_Screw_drawing.svg) · [3D Model](./models/8-32_x_0.421_Screw_model.stl) | ASME B18.3 socket cap screw with oversized flat washer |
| <a id="ref-7"></a>[**#7**](./images/Ref7.png) | Sostenuto foot bracket adjustment bolts (underside of cast iron plate) | `M5 × 0.8 × 9.75 mm` + Lock Washer (Metric) | **4mm Metric** hex bit | [2D Blueprint](./drawings/M5x0.8_x_9.75_Screw_drawing.svg) · [3D Model](./models/M5x0.8_x_9.75_Screw_model.stl) | Mounting & regulation. Service manual calls for 5/32", but **4mm** is the exact metric fit (avoids rounding) |
| <a id="ref-8"></a>[**#8**](./images/Ref8.9.png) | Upper linkage locknut & turnbuckle | `#10-24 UNC` Hex Nut (SAE) | **3/8" SAE** open-end (std + thin) | [2D Blueprint](./drawings/10-24_UNC_HexNut_drawing.svg) · [3D Model](./models/10-24_UNC_HexNut_model.stl) | Up/down adjustment flats (*Ref #8 pic points to adjustment nut; upper thin nut is locknut*) |
| <a id="ref-9"></a>[**#9**](./images/Ref8.9.png) | Lower linkage locknut & lift rod | `1/4-28 UNF` Hex Nut (SAE) | **7/16" SAE** open-end (x2) | [2D Blueprint](./drawings/1-4-28_UNF_HexNut_drawing.svg) · [3D Model](./models/1-4-28_UNF_HexNut_model.stl) | Rotational adjustment flats (*upper nut is locknut*) |

### Keyblock Bolts and Adjustment Screws

| Ref # | Location | Spec | Tool | 2D / 3D CAD | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <a id="ref-10"></a>[**#10**](./images/Ref10.png) | Keyblock adjustment (Bass / Treble) | `M6 × 1.0 × 15.2 mm` Cone Set Screw (Metric) | **3mm Metric** long-reach hex driver | [2D Blueprint](./drawings/M6x1.0_x_15.2_ConePointSetScrew_drawing.svg) · [3D Model](./models/M6x1.0_x_15.2_ConePointSetScrew_model.stl) | Headless ISO 4027 cone-point socket set screw |
| <a id="ref-11"></a>**#11** | Keyblock mounting bolts | `5/16-18 × 2.00"` Slotted Machine Screw + Washer (SAE) | **Slotted** screwdriver | [2D Blueprint](./drawings/5-16-18_x_2in_SlottedMachineScrew_drawing.svg) · [3D Model](./models/5-16-18_x_2in_SlottedMachineScrew_model.stl) | Domed slotted fillister head with oversized flat washer |

### Legs and Lyre

| Ref # | Location | Spec | Tool | 2D / 3D CAD | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <a id="ref-12"></a>**#12** | Legs and Lyre bolts | `M10 × 1.5 × 49.5 mm` Custom Cap Screw (Metric) | **8mm Metric** hex key | [2D Blueprint](./drawings/M10x1.5_x_49.5_CapScrew_drawing.svg) · [3D Model](./models/M10x1.5_x_49.5_CapScrew_model.stl) | Service manual lists either 5/16" or 8mm, but **8mm** is the exact metric fit (avoids rounding). **Grade 12.9 Black Oxide** bolt with 7.5 mm bell-tapered tip |

### Underlever & Action Hardware *(Unconfirmed Transition)*

| Ref # | Location | Spec | Tool | 2D / 3D CAD | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <a id="ref-13"></a>**#13** | Underlever mounts | `#12 × 3"` (`0.264 × 2.963"`) Flat Head Wood Screw (SAE) | **PH3** (#3 Phillips) | [2D Blueprint](./drawings/No12_x_3in_PhillipsWoodScrew_drawing.svg) · [3D Model](./models/No12_x_3in_PhillipsWoodScrew_model.stl) | Observed on case-mounted sostenuto grands; earlier action-mounted sostenuto builds still use classic slotted screws |

---

## 🛠 Additional Tools Needed for Modern NY Steinway Grands

*Click any `[#ref]` link below to jump back to that fastener's photo, 2D blueprint, and 3D model.*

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
- **2026-12-28:** Added dimensioned 2D `.svg` engineering blueprints (`./drawings/`) and threaded 3D `.stl` CAD models (`./models/`) for `#6`–`#13`, added Keyblock mounting bolts (`#11`), and reordered the guide so the Fastener & Screw Chart precedes the Additional Tools list.

---

## 💬 Contribute a Screw Measurement

Have a verified thread gauge reading, caliper length, or PH/PZ/Allen revision note for a recent NY Steinway grand? Drop it in the [**Discussions**](https://github.com) tab!

