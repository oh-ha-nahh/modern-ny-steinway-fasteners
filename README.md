# Close Enough?: Modern NY Steinway Fasteners

Screw maps, fastener specs, and bench notes for recent-production New York Steinway & Sons grand pianos by **oh-ha-nahh**—written from real bench work by someone still learning every day.

> **Scope:** Covers two hardware eras:
> - **Phase 1 (8mm hex leg/lyre bolts + action-mounted sostenuto):** Replaced wedge legs with **8mm hex leg/lyre bolts** ([#12](#ref-12)) while keeping legacy screws elsewhere.
> - **Phase 2 (8mm hex leg/lyre bolts + case-mounted sostenuto):** Kept the **8mm leg/lyre bolts** and added up to **5 Pozidriv (`PZ2`) spots** ([#1–#5](#ref-1)) plus mixed **SAE/metric hex hardware** ([#6–#10](#ref-6)). *(Transition year unconfirmed—share sightings in [Discussions](https://github.com/oh-ha-nahh/modern-ny-steinway-fasteners/discussions))
>
> **Disclaimer:** Unofficial community technician bench documentation—not affiliated with Steinway & Sons.
>
> Licensed under the MIT License. If you reference or share these fastener charts elsewhere, please link back to this repository and credit **oh-ha-nahh**.

---

## 📝 Background & Bench Notes

Classic New York Steinways kept toolkits simple: a few different sizes of slotted drivers for traditional flat-head screws, plus a standard Phillips for the little fallboard spring bit on the case, and the like. When Steinway began updating their hardware—starting around 2012 with the hex leg/lyre bolts and later expanding with the case-mounted sostenuto—I kept running into conflicting advice on whether to carry metric or SAE Allen keys.

Around the same time, I picked up machining as a novice and started cutting threads, which naturally got me paying closer attention to major diameters, thread pitches, and drive standards. I finally broke out my trusty Mitutoyo calipers and thread gauges to measure and log the unfamiliar fasteners on recent-production pianos myself.

**A quick caveat:** Treat these specs as field notes rather than factory gospel. The New York factory can change hardware specs on a whim or use up leftover fasteners on a Wednesday afternoon. I did my best to sample recent builds accurately, but I can make mistakes—I'm still learning and don't pretend to be perfect. If you spot conflicting hardware or different specs in the wild, drop a note in the [Discussions](https://github.com/oh-ha-nahh/modern-ny-steinway-fasteners/discussions) so we can compare notes. Without further ado, here is what's on the bench:

---

## 🔧 Why "Close Enough?" Matters on Modern NY Steinways

Working on a recent New York Steinway grand means navigating a hybrid hardware ecosystem: traditional American imperial (SAE) screws, European Pozidriv (PZ) recesses, and a mix of **SAE and metric** Allen/Hex socket bolts. Treating mixed standards or mismatched wrench fits as "close enough"—using a standard Phillips bit on a Pozidriv head, or reaching for the wrong SAE vs. metric hex key—quickly strips or rounds out fastener heads and creates headaches down the road.

This repository documents fastener dimensions, thread standards, drive types, 2D blueprints, and 3D models.

---

## ⚠️ Before You Turn a Wrench

- **Pozidriv vs. Phillips:** Pozidriv (PZ) vs. Phillips (PH): These drives are not interchangeable—always use a PZ driver on Pozidriv screws and a PH driver on Phillips screws. Under good light, Pozidriv shows four faint diagonal tick marks between the main cross slots, whereas Phillips has only the main cross slots.
- **SAE vs. Metric Hex Keys:** Always match the exact metric or inch hex key to the socket so you do not round out internal corners or socket walls from a sloppy fit.

| **Phillips (`PH`) vs. Pozidriv (`PZ`)** |
| :---: |
| <a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/Pozidriv_Identification.stl"><img src="./images/ph_vs_pz.svg?v=2" alt="Phillips vs. Pozidriv Screw Head Comparison"></a> |

---

## 🎹 Fastener & Screw Chart

> **Note:** This chart maps **only the additional and changed fasteners** introduced on modern New York Steinway grands—standard legacy screws carried over unchanged from classic models are omitted. Click any linked **Location** (`#1`–`#10`) for the bench photo, or click any linked **Spec** (`#6`–`#13`) to jump straight to its **2D Blueprint & interactive 3D Model** below.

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
| <a id="ref-10"></a>**#10** | [Keyblock adjustment (Bass / Treble)](./images/Ref10.png) | [`M6 × 1.0 × 15.2 mm` Cone Set Screw (Metric)](#cad-10) | **3mm Metric** long-reach hex driver | Headless ISO 4027 cone-point socket set screw(~60 mm recess + ~10 mm keyslip screw protrusion = ≥70 mm shank ideal) |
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

## 🎹 Fastener & Screw Chart

> **Note:** Maps **only additional and changed fasteners** on modern NY Steinway grands—standard legacy screws carried over unchanged are omitted. Tap **Location** for the bench photo, or tap **Spec** (`#6`–`#13`) to jump to its **2D Blueprint & 3D Model**.

<details open>
<summary><strong>The Pozidriv (PZ) Spots (#1–#5)</strong> — <em>4 faint diagonal ticks; do not use PH2</em></summary>

- <a id="ref-1"></a>**#1** · [Action stack screws](./images/Ref1.png) — `PZ2` driver *(200mm shank recommended)*
- <a id="ref-2"></a>**#2** · [Key frame rest block screws](./images/Ref2.3.4.png) — `PZ2` driver
- <a id="ref-3"></a>**#3** · [Una corda return spring screws](./images/Ref2.3.4.png) — `PZ2` driver
- <a id="ref-4"></a>**#4** · [Damper tray mounting block screws](./images/Ref2.3.4.png) — `PZ2` driver
- <a id="ref-5"></a>**#5** · [Fallboard brackets to keyblock screws](./images/Ref5.png) — `PZ2` driver

</details>

<details open>
<summary><strong>Sostenuto & Linkage Hardware (#6–#9)</strong></summary>

- <a id="ref-6"></a>**#6** · [Sostenuto rail to mounting brackets](./images/Ref6.png) — [`#8-32 × 0.421"` + Washer (SAE)](#cad-6) · **9/64" SAE** hex bit *(ASME B18.3 socket cap screw + oversized flat washer)*
- <a id="ref-7"></a>**#7** · [Sostenuto foot bracket adjustment bolts (under cast iron plate)](./images/Ref7.png) — [`M5 × 0.8 × 9.75 mm` + Lock Washer (Metric)](#cad-7) · **4mm Metric** hex bit *(Mounting & regulation; manual says 5/32", but **4mm** is exact metric fit)*
- <a id="ref-8"></a>**#8** · [Upper linkage locknut & turnbuckle](./images/Ref8.9.png) — [`#10-24 UNC` Hex Nut (SAE)](#cad-8) · **3/8" SAE** open-end (std + thin) *(Up/down adjustment flats; #8 pic points to adjustment nut, upper thin nut is locknut)*
- <a id="ref-9"></a>**#9** · [Lower linkage locknut & lift rod](./images/Ref8.9.png) — [`1/4-28 UNF` Hex Nut (SAE)](#cad-9) · **7/16" SAE** open-end (×2) *(Rotational adjustment flats; upper nut is locknut)*

</details>

<details open>
<summary><strong>Keyblock Bolts and Adjustment Screws (#10–#11)</strong></summary>

- <a id="ref-10"></a>**#10** · [Keyblock adjustment (Bass / Treble)](./images/Ref10.png) — [`M6 × 1.0 × 15.2 mm` Cone Set Screw (Metric)](#cad-10) · **3mm Metric** long-reach hex *(Headless ISO 4027 cone-point set screw; ~60 mm recess + ~10 mm keyslip protrusion = ≥70 mm shank ideal)*
- <a id="ref-11"></a>**#11** · Keyblock mounting bolts — [`5/16-18 × 2.00"` Slotted Machine Screw + Washer (SAE)](#cad-11) · **Slotted** screwdriver *(Domed slotted fillister head + oversized flat washer)*

</details>

<details open>
<summary><strong>Legs and Lyre (#12)</strong></summary>

- <a id="ref-12"></a>**#12** · Legs and Lyre bolts — [`M10 × 1.5 × 49.5 mm` Custom Cap Screw (Metric)](#cad-12) · **8mm Metric** hex key *(Manual lists 5/16" or 8mm; **8mm** is exact metric fit. Grade 12.9 Black Oxide, 7.5 mm bell-tapered tip)*

</details>

<details open>
<summary><strong>Underlever & Action Hardware (#13)</strong> — <em>Unconfirmed Transition</em></summary>

- <a id="ref-13"></a>**#13** · Underlever mounts — [`#12 × 3"` (`0.264 × 2.963"`) Flat Head Wood Screw (SAE)](#cad-13) · **PH3** (#3 Phillips) *(Case-mounted sostenuto grands; earlier action-mounted sostenuto builds still use classic slotted screws)*

</details>

---

## 📐 2D / 3D Engineering Blueprints & Models (#6–#13)

> [!TIP]
> **👆 Click any blueprint image below to open the interactive 3D model** (rotate, zoom, and inspect the threads in your browser). Click **↑ Chart** to jump back up to the fastener table.

<table>
  <tr>
    <th width="50%" align="center"><a id="cad-6"></a><strong>#6</strong> · <code>#8-32 × 0.421"</code> · <em>Click image for 3D</em> (<a href="#ref-6">↑ Chart</a>)</th>
    <th width="50%" align="center"><a id="cad-7"></a><strong>#7</strong> · <code>M5 × 0.8 × 9.75 mm</code> · <em>Click image for 3D</em> (<a href="#ref-7">↑ Chart</a>)</th>
  </tr>
  <tr>
    <td align="center"><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/8-32_x_0.421_Screw_model.stl"><img src="./drawings/8-32_x_0.421_Screw_drawing.svg" width="420" alt="#8-32 Blueprint - Click for 3D Model"></a></td>
    <td align="center"><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/M5x0.8_x_9.75_Screw_model.stl"><img src="./drawings/M5x0.8_x_9.75_Screw_drawing.svg" width="420" alt="M5x0.8 Blueprint - Click for 3D Model"></a></td>
  </tr>
  <tr>
    <th width="50%" align="center"><a id="cad-8"></a><strong>#8</strong> · <code>#10-24 UNC</code> Hex Nut · <em>Click image for 3D</em> (<a href="#ref-8">↑ Chart</a>)</th>
    <th width="50%" align="center"><a id="cad-9"></a><strong>#9</strong> · <code>1/4-28 UNF</code> Hex Nut · <em>Click image for 3D</em> (<a href="#ref-9">↑ Chart</a>)</th>
  </tr>
  <tr>
    <td align="center"><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/10-24_UNC_HexNut_model.stl"><img src="./drawings/10-24_UNC_HexNut_drawing.svg" width="420" alt="10-24 Hex Nut Blueprint - Click for 3D Model"></a></td>
    <td align="center"><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/1-4-28_UNF_HexNut_model.stl"><img src="./drawings/1-4-28_UNF_HexNut_drawing.svg" width="420" alt="1/4-28 Hex Nut Blueprint - Click for 3D Model"></a></td>
  </tr>
  <tr>
    <th width="50%" align="center"><a id="cad-10"></a><strong>#10</strong> · <code>M6 × 1.0 × 15.2 mm</code> Screw · <em>Click image for 3D</em><br>(<a href="#ref-10">↑ Chart</a>)</th>
    <th width="50%" align="center"><a id="cad-11"></a><strong>#11</strong> · <code>5/16-18 × 2.00"</code> Slotted · <em>Click image for 3D</em><br>(<a href="#ref-11">↑ Chart</a>)</th>
  </tr>
  <tr>
    <td align="center"><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/M6x1.0_x_15.2_ConePointSetScrew_model.stl"><img src="./drawings/M6x1.0_x_15.2_ConePointSetScrew_drawing.svg" width="420" alt="M6x1.0 Set Screw Blueprint - Click for 3D Model"></a></td>
    <td align="center"><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/5-16-18_x_2in_SlottedMachineScrew_model.stl"><img src="./drawings/5-16-18_x_2in_SlottedMachineScrew_drawing.svg" width="420" alt="5/16-18 Slotted Screw Blueprint - Click for 3D Model"></a></td>
  </tr>
  <tr>
    <th width="50%" align="center"><a id="cad-12"></a><strong>#12</strong> · <code>M10 × 1.5 × 49.5 mm</code> Screw · <em>Click image for 3D</em><br>(<a href="#ref-12">↑ Chart</a>)</th>
    <th width="50%" align="center"><a id="cad-13"></a><strong>#13</strong> · <code>#12 × 3"</code> Wood Screw · <em>Click image for 3D</em><br>(<a href="#ref-13">↑ Chart</a>)</th>
  </tr>
  <tr>
    <td align="center"><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/M10x1.5_x_49.5_CapScrew_model.stl"><img src="./drawings/M10x1.5_x_49.5_CapScrew_drawing.svg" width="420" alt="M10x1.5 Cap Screw Blueprint - Click for 3D Model"></a></td>
    <td align="center"><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/No12_x_3in_PhillipsWoodScrew_model.stl"><img src="./drawings/No12_x_3in_PhillipsWoodScrew_drawing.svg" width="420" alt="No. 12 Wood Screw Blueprint - Click for 3D Model"></a></td>
  </tr>
</table>

---

## 🛠 Additional Tools Needed for Modern NY Steinway Grands

Depending on how you pack your tool roll, you can either build out a modular **1/4" hex bit kit (Option A)** or carry **dedicated standalone drivers/L-keys (Option B)**, plus open-end wrenches for the sostenuto linkage nuts.

> **Phase 1 Note:** If you are only servicing a **Phase 1** piano (8mm hex leg/lyre bolts + action-mounted sostenuto), you only need the **`8mm` metric hex** entry below. **Phase 2** pianos (case-mounted sostenuto) require the full list.
  
| Size / Drive | Used On | Option A: 1/4" Hex Bit System | Option B: Standalone Tool |
| :--- | :--- | :--- | :--- |
| **Pozidriv `PZ2`** | [#1](#ref-1)–[#5](#ref-5) *(Action, keyframe, fallboard)* | Standard `PZ2` 1/4" insert bit — [McMaster 7189A28](https://www.mcmaster.com/7189A28) *(note: short holders may not reach deep action screws, and **PZ2 bits wedge tightly into the screw recess**—often pulling free from magnetic/non-locking bit holders)* | **8" (200mm) shank screwdriver** *(Recommended for #1)* — [McMaster 9708N116](https://www.mcmaster.com/9708N116) *(Wera)* or [Amazon (`Wera 05009317001`)](https://www.amazon.com/s?k=Wera+05009317001) |
| **`9/64"` SAE Hex** | [#6](#ref-6) *(Sostenuto rail)* | [McMaster 8526A65](https://www.mcmaster.com/8526A65) | L-key (4-1/8" OAL) — [McMaster 7122A45](https://www.mcmaster.com/7122A45) |
| **`4mm` Metric Hex** | [#7](#ref-7) *(Sostenuto foot bracket)* | [McMaster 7389A24](https://www.mcmaster.com/7389A24) | L-key (4-7/16" OAL) — [McMaster 6958A14](https://www.mcmaster.com/6958A14) |
| **`3mm` Metric Hex** | [#10](#ref-10) *(Keyblock adjustment)* | *Not recommended (recess is ~60 mm deep)* | **Long-reach hex driver (≥70 mm shank)** — [Wera `05023110001`](https://www.amazon.com/s?k=Wera+05023110001) *(or L-key, 5-3/16" OAL — [McMaster 9766N47](https://www.mcmaster.com/9766N47))* |
| **`8mm` Metric Hex** *(Phase 1 & 2)* | [#12](#ref-12) *(Legs & Lyre)* | [McMaster 7389A27](https://www.mcmaster.com/7389A27) *(if your 1/4" driver handles the torque)* | Heavy-duty L-key (6-5/16" OAL) — [McMaster 6958A17](https://www.mcmaster.com/6958A17) |
| **`3/8"` & `7/16"` SAE Open-End** | [#8](#ref-8), [#9](#ref-9) *(Sostenuto linkage nuts)* | *N/A (Open-end wrenches required)* | **1x thin-walled** + **1x standard** `3/8" × 7/16"` wrench (or 1x thin + adjustable) — [Amazon (`Capri 3/8 x 7/16 thin`)](https://www.amazon.com/s?k=Capri+thin+wrench+3%2F8+x+7%2F16) |
| **Phillips `PH3`** | [#13](#ref-13) *(Underlever mounts)* | Standard `PH3` 1/4" insert bit — [McMaster 5750A43](https://www.mcmaster.com/5750A43) | Standard `#3` Phillips screwdriver |

