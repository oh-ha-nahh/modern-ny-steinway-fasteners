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

> **Note:** This chart maps **only the additional and changed fasteners** introduced on modern New York Steinway grands—standard legacy screws carried over unchanged from classic models are omitted. Tap any linked **Location** for the bench photo, or expand **📐 Blueprint & Live 3D Model ▾** inside `#6`–`#13` to inspect the 2D drawing and spin the 3D model without leaving your spot.

### The Pozidriv (PZ) Spots

*Inspect for 4 faint diagonal tick marks between the main cross slots—do not use a standard Phillips (`PH2`) driver.*

| Fastener & Location | Spec & Required Tool |
| :--- | :--- |
| <a id="ref-1"></a>**#1** · [Action stack screws](./images/Ref1.png)<br><sub>200mm shank screwdriver is recommended</sub> | `PZ2`<br>🔧 **Pozidriv `PZ2`** screwdriver |
| <a id="ref-2"></a>**#2** · [Key frame rest block screws](./images/Ref2.3.4.png) | `PZ2`<br>🔧 **Pozidriv `PZ2`** |
| <a id="ref-3"></a>**#3** · [Una corda return spring screws](./images/Ref2.3.4.png) | `PZ2`<br>🔧 **Pozidriv `PZ2`** |
| <a id="ref-4"></a>**#4** · [Damper tray mounting block screws](./images/Ref2.3.4.png) | `PZ2`<br>🔧 **Pozidriv `PZ2`** |
| <a id="ref-5"></a>**#5** · [Fallboard brackets to keyblock screws](./images/Ref5.png) | `PZ2`<br>🔧 **Pozidriv `PZ2`** |

### Sostenuto & Linkage Hardware

| Fastener & Location | Spec & Required Tool |
| :--- | :--- |
| <a id="ref-6"></a>**#6** · [Sostenuto rail brackets](./images/Ref6.png)<br><sub>Rail to mounting brackets · ASME B18.3 socket cap screw with oversized flat washer</sub> | `#8-32 × 0.421"` + Washer (SAE)<br>🔧 **9/64" SAE** hex bit<br><details><summary>📐 <b>Blueprint & Live 3D Model ▾</b></summary><br><img src="./drawings/8-32_x_0.421_Screw_drawing.svg" style="width:100%; max-width:400px; background:#ffffff; border:1px solid #d0d7de; border-radius:6px; padding:6px;" alt="#8-32 Blueprint"><br><iframe src="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/8-32_x_0.421_Screw_model.stl" width="100%" height="280" style="border:1px solid #d0d7de; border-radius:8px; margin-top:8px;" loading="lazy" title="#8-32 3D Model"></iframe><br><sub><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/8-32_x_0.421_Screw_model.stl" target="_blank">Open full-screen 3D viewer ↗</a></sub></details> |
| <a id="ref-7"></a>**#7** · [Sostenuto foot bracket bolts](./images/Ref7.png)<br><sub>Underside of cast iron plate · Mounting & regulation. Service manual calls for 5/32", but <b>4mm</b> is the exact metric fit (avoids rounding)</sub> | `M5 × 0.8 × 9.75 mm` + Lock Washer (Metric)<br>🔧 **4mm Metric** hex bit<br><details><summary>📐 <b>Blueprint & Live 3D Model ▾</b></summary><br><img src="./drawings/M5x0.8_x_9.75_Screw_drawing.svg" style="width:100%; max-width:400px; background:#ffffff; border:1px solid #d0d7de; border-radius:6px; padding:6px;" alt="M5x0.8 Blueprint"><br><iframe src="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/M5x0.8_x_9.75_Screw_model.stl" width="100%" height="280" style="border:1px solid #d0d7de; border-radius:8px; margin-top:8px;" loading="lazy" title="M5x0.8 3D Model"></iframe><br><sub><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/M5x0.8_x_9.75_Screw_model.stl" target="_blank">Open full-screen 3D viewer ↗</a></sub></details> |
| <a id="ref-8"></a>**#8** · [Upper linkage locknut & turnbuckle](./images/Ref8.9.png)<br><sub>Up/down adjustment flats (<i>Ref #8 pic points to adjustment nut; upper thin nut is locknut</i>)</sub> | `#10-24 UNC` Hex Nut (SAE)<br>🔧 **3/8" SAE** open-end (std + thin)<br><details><summary>📐 <b>Blueprint & Live 3D Model ▾</b></summary><br><img src="./drawings/10-24_UNC_HexNut_drawing.svg" style="width:100%; max-width:400px; background:#ffffff; border:1px solid #d0d7de; border-radius:6px; padding:6px;" alt="10-24 Hex Nut Blueprint"><br><iframe src="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/10-24_UNC_HexNut_model.stl" width="100%" height="280" style="border:1px solid #d0d7de; border-radius:8px; margin-top:8px;" loading="lazy" title="10-24 Hex Nut 3D Model"></iframe><br><sub><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/10-24_UNC_HexNut_model.stl" target="_blank">Open full-screen 3D viewer ↗</a></sub></details> |
| <a id="ref-9"></a>**#9** · [Lower linkage locknut & lift rod](./images/Ref8.9.png)<br><sub>Rotational adjustment flats (<i>upper nut is locknut</i>)</sub> | `1/4-28 UNF` Hex Nut (SAE)<br>🔧 **7/16" SAE** open-end (x2)<br><details><summary>📐 <b>Blueprint & Live 3D Model ▾</b></summary><br><img src="./drawings/1-4-28_UNF_HexNut_drawing.svg" style="width:100%; max-width:400px; background:#ffffff; border:1px solid #d0d7de; border-radius:6px; padding:6px;" alt="1/4-28 Hex Nut Blueprint"><br><iframe src="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/1-4-28_UNF_HexNut_model.stl" width="100%" height="280" style="border:1px solid #d0d7de; border-radius:8px; margin-top:8px;" loading="lazy" title="1/4-28 Hex Nut 3D Model"></iframe><br><sub><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/1-4-28_UNF_HexNut_model.stl" target="_blank">Open full-screen 3D viewer ↗</a></sub></details> |

### Keyblock Bolts and Adjustment Screws

| Fastener & Location | Spec & Required Tool |
| :--- | :--- |
| <a id="ref-10"></a>**#10** · [Keyblock adjustment (Bass / Treble)](./images/Ref10.png)<br><sub>Headless ISO 4027 cone-point socket set screw (~60 mm recess + ~10 mm keyslip screw protrusion = ≥70 mm shank ideal)</sub> | `M6 × 1.0 × 15.2 mm` Cone Set Screw (Metric)<br>🔧 **3mm Metric** long-reach hex driver<br><details><summary>📐 <b>Blueprint & Live 3D Model ▾</b></summary><br><img src="./drawings/M6x1.0_x_15.2_ConePointSetScrew_drawing.svg" style="width:100%; max-width:400px; background:#ffffff; border:1px solid #d0d7de; border-radius:6px; padding:6px;" alt="M6x1.0 Set Screw Blueprint"><br><iframe src="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/M6x1.0_x_15.2_ConePointSetScrew_model.stl" width="100%" height="280" style="border:1px solid #d0d7de; border-radius:8px; margin-top:8px;" loading="lazy" title="M6x1.0 Set Screw 3D Model"></iframe><br><sub><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/M6x1.0_x_15.2_ConePointSetScrew_model.stl" target="_blank">Open full-screen 3D viewer ↗</a></sub></details> |
| <a id="ref-11"></a>**#11** · Keyblock mounting bolts<br><sub>Domed slotted fillister head with oversized flat washer</sub> | `5/16-18 × 2.00"` Slotted Machine Screw + Washer (SAE)<br>🔧 **Slotted** screwdriver<br><details><summary>📐 <b>Blueprint & Live 3D Model ▾</b></summary><br><img src="./drawings/5-16-18_x_2in_SlottedMachineScrew_drawing.svg" style="width:100%; max-width:400px; background:#ffffff; border:1px solid #d0d7de; border-radius:6px; padding:6px;" alt="5/16-18 Slotted Screw Blueprint"><br><iframe src="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/5-16-18_x_2in_SlottedMachineScrew_model.stl" width="100%" height="280" style="border:1px solid #d0d7de; border-radius:8px; margin-top:8px;" loading="lazy" title="5/16-18 Slotted Screw 3D Model"></iframe><br><sub><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/5-16-18_x_2in_SlottedMachineScrew_model.stl" target="_blank">Open full-screen 3D viewer ↗</a></sub></details> |

### Legs and Lyre

| Fastener & Location | Spec & Required Tool |
| :--- | :--- |
| <a id="ref-12"></a>**#12** · Legs and Lyre bolts<br><sub>Service manual lists either 5/16" or 8mm, but <b>8mm</b> is the exact metric fit (avoids rounding). <b>Grade 12.9 Black Oxide</b> bolt with 7.5 mm bell-tapered tip</sub> | `M10 × 1.5 × 49.5 mm` Custom Cap Screw (Metric)<br>🔧 **8mm Metric** hex key<br><details><summary>📐 <b>Blueprint & Live 3D Model ▾</b></summary><br><img src="./drawings/M10x1.5_x_49.5_CapScrew_drawing.svg" style="width:100%; max-width:400px; background:#ffffff; border:1px solid #d0d7de; border-radius:6px; padding:6px;" alt="M10x1.5 Cap Screw Blueprint"><br><iframe src="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/M10x1.5_x_49.5_CapScrew_model.stl" width="100%" height="280" style="border:1px solid #d0d7de; border-radius:8px; margin-top:8px;" loading="lazy" title="M10x1.5 Cap Screw 3D Model"></iframe><br><sub><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/M10x1.5_x_49.5_CapScrew_model.stl" target="_blank">Open full-screen 3D viewer ↗</a></sub></details> |

### Underlever & Action Hardware *(Unconfirmed Transition)*

| Fastener & Location | Spec & Required Tool |
| :--- | :--- |
| <a id="ref-13"></a>**#13** · Underlever mounts<br><sub>Observed on case-mounted sostenuto grands; earlier action-mounted sostenuto builds still use classic slotted screws</sub> | `#12 × 3"` (`0.264 × 2.963"`) Flat Head Wood Screw (SAE)<br>🔧 **PH3** (#3 Phillips)<br><details><summary>📐 <b>Blueprint & Live 3D Model ▾</b></summary><br><img src="./drawings/No12_x_3in_PhillipsWoodScrew_drawing.svg" style="width:100%; max-width:400px; background:#ffffff; border:1px solid #d0d7de; border-radius:6px; padding:6px;" alt="No. 12 Wood Screw Blueprint"><br><iframe src="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/No12_x_3in_PhillipsWoodScrew_model.stl" width="100%" height="280" style="border:1px solid #d0d7de; border-radius:8px; margin-top:8px;" loading="lazy" title="No. 12 Wood Screw 3D Model"></iframe><br><sub><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/No12_x_3in_PhillipsWoodScrew_model.stl" target="_blank">Open full-screen 3D viewer ↗</a></sub></details> |

---

## 🛠 Additional Tools Needed for Modern NY Steinway Grands

Depending on how you pack your tool roll, you can either build out a modular **1/4" hex bit kit (Option A)** or carry **dedicated standalone drivers/L-keys (Option B)**, plus open-end wrenches for the sostenuto linkage nuts.

> **Phase 1 Note:** If you are only servicing a **Phase 1** piano (8mm hex leg/lyre bolts + action-mounted sostenuto), you only need the **`8mm` metric hex** entry below. **Phase 2** pianos (case-mounted sostenuto) require the full list.

| Size / Drive & Usage | Recommended Tool Options |
| :--- | :--- |
| **Pozidriv `PZ2`**<br><sub>Used on [#1](#ref-1)–[#5](#ref-5) *(Action, keyframe, fallboard)*</sub> | **Option A (1/4" Bit):** Standard `PZ2` insert bit — [McMaster](https://mcmaster.com)<br><sub>⚠️ Short holders may not reach deep action screws, and <b>PZ2 bits wedge tightly</b>—often pulling free from magnetic/non-locking holders.</sub><br>**Option B (Standalone):** **8" (200mm) shank screwdriver** *(Recommended for #1)* — [McMaster](https://mcmaster.com) · [Amazon (Wera)](https://amazon.com) |
| **`9/64"` SAE Hex**<br><sub>Used on [#6](#ref-6) *(Sostenuto rail)*</sub> | **Option A (1/4" Bit):** [McMaster](https://mcmaster.com)<br>**Option B (Standalone):** L-key (4-1/8" OAL) — [McMaster](https://mcmaster.com) |
| **`4mm` Metric Hex**<br><sub>Used on [#7](#ref-7) *(Sostenuto foot bracket)*</sub> | **Option A (1/4" Bit):** [McMaster](https://mcmaster.com)<br>**Option B (Standalone):** L-key (4-7/16" OAL) — [McMaster](https://mcmaster.com) |
| **`3mm` Metric Hex**<br><sub>Used on [#10](#ref-10) *(Keyblock adjustment)*</sub> | **Option A (1/4" Bit):** *Not recommended (recess is ~60 mm deep)*<br>**Option B (Standalone):** **Long-reach hex driver (≥70 mm shank)** — [Amazon (Wera)](https://amazon.com) · [McMaster L-key (5-3/16" OAL)](https://mcmaster.com) |
| **`8mm` Metric Hex** *(Phase 1 & 2)*<br><sub>Used on [#12](#ref-12) *(Legs & Lyre)*</sub> | **Option A (1/4" Bit):** [McMaster](https://mcmaster.com) *(if your 1/4" driver handles the torque)*<br>**Option B (Standalone):** Heavy-duty L-key (6-5/16" OAL) — [McMaster](https://mcmaster.com) |
| **`3/8"` & `7/16"` SAE Open-End**<br><sub>Used on [#8](#ref-8), [#9](#ref-9) *(Sostenuto linkage nuts)*</sub> | **Standalone Only:** **1x thin-walled** + **1x standard** `3/8" × 7/16"` wrench *(or 1x thin + adjustable)* — [Amazon (Capri Thin)](https://amazon.com) |
| **Phillips `PH3`**<br><sub>Used on [#13](#ref-13) *(Underlever mounts)*</sub> | **Option A (1/4" Bit):** Standard `PH3` insert bit — [McMaster](https://mcmaster.com)<br>**Option B (Standalone):** Standard `#3` Phillips screwdriver |


