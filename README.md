# Close Enough?: Modern NY Steinway Fasteners

Screw maps, fastener specs, and bench notes for recent-production New York Steinway & Sons grand pianos by **oh-ha-nahh**, written from real bench work by someone still learning every day.

> **Scope:** Covers two hardware eras:
> - **Phase 1 (8mm hex leg/lyre bolts + action-mounted sostenuto):** Replaced wedge legs with **8mm hex leg/lyre bolts** ([#12](#ref-12)) while keeping legacy screws elsewhere.
> - **Phase 2 (8mm hex leg/lyre bolts + case-mounted sostenuto + recessed hex screws on keyblocks):** Kept the **8mm leg/lyre bolts** and added up to **5 Pozidriv (`PZ2`) spots** ([#1–#5](#ref-1)) plus mixed **SAE/metric hex hardware** ([#6–#10](#ref-6)). *(Transition year or additional phases unconfirmed, share sightings in [Discussions](https://github.com/oh-ha-nahh/modern-ny-steinway-fasteners/discussions))
>
> **Disclaimer:** Unofficial community technician bench documentation—not affiliated with Steinway & Sons.
>
> Licensed under the MIT License. If you reference or share these fastener charts elsewhere, please link back to this repository and credit **oh-ha-nahh**.

---

## 📝 Background & Bench Notes

Classic New York Steinways kept toolkits simple: a few different sizes of slotted drivers for traditional flat-head screws, plus a standard Phillips for the little fallboard spring bit on the case, and the like. When Steinway began updating their leg and lyre hardware starting around 2007 with hex bolts, and later expanded to the case-mounted sostenuto and recessed hex screws on the keyblocks, I kept running into conflicting advice on whether to carry metric or SAE Allen keys.

Recently, alongside woodturning on my lathe, I started adding metal fabrication, brazing, and thread cutting to my custom tool making hobby. Working with metal naturally got me paying closer attention to major diameters, thread pitches, and drive standards, so I finally broke out my calipers and thread gauges to measure and log the added fasteners on recent production Steinways myself.

**A quick caveat:** Treat these specs as field notes rather than factory gospel. The New York factory can change hardware specs on a whim or use up leftover fasteners on a Wednesday afternoon (just kidding, lol). I did my best to sample recent builds accurately, but if you spot conflicting hardware or different specs in the wild, drop a note in the [Discussions](https://github.com/oh-ha-nahh/modern-ny-steinway-fasteners/discussions) so we can compare notes. Without further ado, here is what's on the bench!

---

## 🔧 Why "Close Enough?" Matters on Modern NY Steinways

Working on a recent New York Steinway grand means navigating a hybrid hardware ecosystem: traditional American imperial (SAE) screws, European Pozidriv (PZ) recesses, and a mix of **SAE and metric** Allen/Hex socket bolts. Treating mixed standards or mismatched wrench fits as "close enough"—using a standard Phillips bit on a Pozidriv head, or reaching for the wrong SAE vs. metric hex key can strips or rounds out fastener heads and creates headaches down the road.

This repository documents fastener dimensions, thread standards, drive types, 2D blueprints, and 3D models.

---

## ⚠️ Before You Turn a Wrench

- **Pozidriv vs. Phillips:** Pozidriv (PZ) vs. Phillips (PH): These drives are not interchangeable—always use a PZ driver on Pozidriv screws and a PH driver on Phillips screws. Under good light, Pozidriv shows **four faint diagonal tick marks** between the main cross slots, whereas Phillips has only the main cross slots.
- **SAE vs. Metric Hex Keys:** Always match the exact metric or inch hex key to the socket so you do not round out internal corners or socket walls from a sloppy fit.

| **Phillips (PH) vs. Pozidriv (PZ)** |
| :---: |
| <a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/Pozidriv_Identification.stl"><img src="./images/ph_vs_pz.svg?v=2" alt="Phillips vs. Pozidriv Screw Head Comparison"><br><img src="./images/pz_bench_examples.svg?v=4" alt="Real bench examples of Pozidriv PZ2 screw heads"></a> |

---

## 🎹 Fastener & Screw Chart

> **Note:** This chart maps **only the additional and changed fasteners** introduced on modern New York Steinway grands—standard legacy screws carried over unchanged from classic models are omitted. Tap any linked **Location** for the bench photo, or expand **📐 Blueprint & Live 3D Model ** inside `#6`–`#13` to inspect the 2D drawing and spin the 3D model without leaving your spot.

### The Pozidriv (PZ) Spots

*Inspect for 4 faint diagonal tick marks between the main cross slots—do not use a standard Phillips (`PH2`) driver.*

| Fastener & Location | Spec & Required Tool |
| :--- | :--- |
| <a id="ref-1"></a>**#1** · [Action stack screws](./images/Ref1.png)<br><sub>200mm shank screwdriver is recommended</sub> | `PZ2`<br>🔧 **Pozidriv `PZ2`** screwdriver |
| <a id="ref-2"></a>**#2** · [Key frame rest block screws](./images/Ref2.3.4.png) | `PZ2`<br>🔧 **Pozidriv `PZ2`** |
| <a id="ref-3"></a>**#3** · [Una corda return spring screws](./images/Ref2.3.4.png) | `PZ2`<br>🔧 **Pozidriv `PZ2`** |
| <a id="ref-4"></a>**#4** · [Damper tray mounting block screws](./images/Ref2.3.4.png) | `PZ2`<br>🔧 **Pozidriv `PZ2`** |
| <a id="ref-5"></a>**#5** · [Fallboard mount bracket (on keyblock) screws](./images/Ref5.png) | `PZ2`<br>🔧 **Pozidriv `PZ2`** |

### Sostenuto & Linkage Hardware

| Fastener & Location | Spec & Required Tool |
| :--- | :--- |
| <a id="ref-6"></a>**#6** · [Sostenuto rail brackets](./images/Ref6.png)<br><sub>Rail to mounting brackets · ASME B18.3 socket cap screw with oversized flat washer</sub> | `#8-32 × 0.421" + Washer (SAE)`<br>🔧 **9/64" SAE** hex bit<br><details><summary>📐 <b>*Blueprint & Live 3D Model* </b></summary><br><img src="./drawings/8-32_x_0.421_Screw_drawing.svg" style="width:100%; max-width:400px; background:#ffffff; border:1px solid #d0d7de; border-radius:6px; padding:6px;" alt="#8-32 Blueprint"><br><sub><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/8-32_x_0.421_Screw_model.stl" target="_blank">Open full-screen 3D viewer ↗</a></sub></details> |
| <a id="ref-7"></a>**#7** · [Sostenuto foot bracket bolts](./images/Ref7.png)<br><sub>Underside of cast iron plate · Mounting & regulation. Service manual calls for 5/32", but <b>4mm</b> is the exact metric fit (avoids rounding)</sub> | `M5 × 0.8 × 9.75 mm + Lock Washer (Metric)`<br>🔧 **4mm Metric** hex bit<br><details><summary>📐 <b>*Blueprint & Live 3D Model* </b></summary><br><img src="./drawings/M5x0.8_x_9.75_Screw_drawing.svg" style="width:100%; max-width:400px; background:#ffffff; border:1px solid #d0d7de; border-radius:6px; padding:6px;" alt="M5x0.8 Blueprint"><br><sub><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/M5x0.8_x_9.75_Screw_model.stl" target="_blank">Open full-screen 3D viewer ↗</a></sub></details> |
| <a id="ref-8"></a>**#8** · [Upper linkage locknut & turnbuckle](./images/Ref8.9.png)<br><sub>Up/down adjustment flats (<i>Ref #8 pic points to adjustment nut; upper thin nut is locknut</i>)</sub> | `#10-24 UNC Hex Nut (SAE)`<br>🔧 **3/8" SAE** open-end (std + thin)<br><details><summary>📐 <b>*Blueprint & Live 3D Model* </b></summary><br><img src="./drawings/10-24_UNC_HexNut_drawing.svg" style="width:100%; max-width:400px; background:#ffffff; border:1px solid #d0d7de; border-radius:6px; padding:6px;" alt="10-24 Hex Nut Blueprint"><br><sub><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/10-24_UNC_HexNut_model.stl" target="_blank">Open full-screen 3D viewer ↗</a></sub></details> |
| <a id="ref-9"></a>**#9** · [Lower linkage locknut & lift rod](./images/Ref8.9.png)<br><sub>Rotational adjustment flats (<i>upper nut is locknut</i>)</sub> | `1/4-28 UNF Hex Nut (SAE)`<br>🔧 **7/16" SAE** open-end (x2)<br><details><summary>📐 <b>*Blueprint & Live 3D Model* </b></summary><br><img src="./drawings/1-4-28_UNF_HexNut_drawing.svg" style="width:100%; max-width:400px; background:#ffffff; border:1px solid #d0d7de; border-radius:6px; padding:6px;" alt="1/4-28 Hex Nut Blueprint"><br><sub><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/1-4-28_UNF_HexNut_model.stl" target="_blank">Open full-screen 3D viewer ↗</a></sub></details> |

### Keyblock Bolts and Adjustment Screws

| Fastener & Location | Spec & Required Tool |
| :--- | :--- |
| <a id="ref-10"></a>**#10** · [Keyblock adjustment (Bass / Treble)](./images/Ref10.png)<br><sub>Headless ISO 4027 cone-point socket set screw (~60 mm recess + ~10 mm keyslip screw protrusion = ≥70 mm shank ideal)</sub> | `M6 × 1.0 × 15.2 mm Cone Set Screw (Metric)`<br>🔧 **3mm Metric** long-reach hex driver<br><details><summary>📐 <b>*Blueprint & Live 3D Model* </b></summary><br><img src="./drawings/M6x1.0_x_15.2_ConePointSetScrew_drawing.svg" style="width:100%; max-width:400px; background:#ffffff; border:1px solid #d0d7de; border-radius:6px; padding:6px;" alt="M6x1.0 Set Screw Blueprint"><br><sub><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/M6x1.0_x_15.2_ConePointSetScrew_model.stl" target="_blank">Open full-screen 3D viewer ↗</a></sub></details> |
| <a id="ref-11"></a>**#11** · Keyblock mounting bolts<br><sub>Domed slotted fillister head with oversized flat washer</sub> | `5/16-18 × 2.00" Slotted Machine Screw + Washer (SAE)`<br>🔧 **Slotted** screwdriver<br><details><summary>📐 <b>*Blueprint & Live 3D Model* </b></summary><br><img src="./drawings/5-16-18_x_2in_SlottedMachineScrew_drawing.svg" style="width:100%; max-width:400px; background:#ffffff; border:1px solid #d0d7de; border-radius:6px; padding:6px;" alt="5/16-18 Slotted Screw Blueprint"><br><sub><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/5-16-18_x_2in_SlottedMachineScrew_model.stl" target="_blank">Open full-screen 3D viewer ↗</a></sub></details> |

### Legs and Lyre

| Fastener & Location | Spec & Required Tool |
| :--- | :--- |
| <a id="ref-12"></a>**#12** · Legs and Lyre bolts<br><sub>Service manual lists either 5/16" or 8mm, but <b>8mm</b> is the exact metric fit (avoids rounding). <b>Grade 12.9 Black Oxide</b> bolt with 7.5 mm bell-tapered tip</sub> | `M10 × 1.5 × 49.5 mm Custom Cap Screw (Metric)`<br>🔧 **8mm Metric** hex key<br><details><summary>📐 <b>*Blueprint & Live 3D Model* </b></summary><br><img src="./drawings/M10x1.5_x_49.5_CapScrew_drawing.svg" style="width:100%; max-width:400px; background:#ffffff; border:1px solid #d0d7de; border-radius:6px; padding:6px;" alt="M10x1.5 Cap Screw Blueprint"><br><sub><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/M10x1.5_x_49.5_CapScrew_model.stl" target="_blank">Open full-screen 3D viewer ↗</a></sub></details> |

### Underlever & Action Hardware *(Unconfirmed Transition)*

| Fastener & Location | Spec & Required Tool |
| :--- | :--- |
| <a id="ref-13"></a>**#13** · Underlever mounts<br><sub>Observed on case-mounted sostenuto grands; earlier action-mounted sostenuto builds still use classic slotted screws</sub> | `#12 × 3" (0.264 × 2.963") Flat Head Wood Screw (SAE)`<br>🔧 **PH3** (#3 Phillips)<br><details><summary>📐 <b>*Blueprint & Live 3D Model* </b></summary><br><img src="./drawings/No12_x_3in_PhillipsWoodScrew_drawing.svg" style="width:100%; max-width:400px; background:#ffffff; border:1px solid #d0d7de; border-radius:6px; padding:6px;" alt="No. 12 Wood Screw Blueprint"><br><sub><a href="https://oh-ha-nahh.github.io/modern-ny-steinway-fasteners/viewer.html?model=models/No12_x_3in_PhillipsWoodScrew_model.stl" target="_blank">Open full-screen 3D viewer ↗</a></sub></details> |

---

## 🛠 Additional Tools Needed for Modern NY Steinway Grands

Depending on how you pack your tool roll, you can pair a modular 1/4" hex bit kit with a few standalone drivers/L-keys, or carry all standalone tools, plus open-end wrenches for the sostenuto linkage nuts.

> **Phase 1 Note:** If you are only servicing a **Phase 1** piano (8mm hex leg/lyre bolts + action-mounted sostenuto), you only need the **`8mm` metric hex** entry below. **Phase 2** pianos (case-mounted sostenuto) require the full list.

| Size / Drive & Usage | Recommended Tool Options |
| :--- | :--- |
| **Pozidriv `PZ2`**<br><sub>Used on [#1](#ref-1)–[#5](#ref-1) *(Action, keyframe, fallboard)*</sub> | • 1/4" Bit: [McMaster 7189A28](https://www.mcmaster.com/7189A28)<br><sub>⚠️ PZ2 bits wedge tightly and often pulling free from magnetic/non-locking holders.</sub><br><br>• Standalone: 8" (200mm) shank screwdriver *(Recommended)* - [McMaster 9708N116](https://www.mcmaster.com/9708N116) · [Amazon (`Wera 05009317001`)](https://www.amazon.com/s?k=Wera+05009317001) |
| **`9/64"` SAE Hex**<br><sub>Used on [#6](#ref-6) *(Sostenuto rail)*</sub> | • 1/4" Bit: [McMaster 8526A65](https://www.mcmaster.com/8526A65)<br>• Standalone: L-key (4-1/8" OAL) - [McMaster 7122A45](https://www.mcmaster.com/7122A45) |
| **`4mm` Metric Hex**<br><sub>Used on [#7](#ref-7) *(Sostenuto foot bracket)*</sub> | • 1/4" Bit: [McMaster 7389A24](https://www.mcmaster.com/7389A24)<br>• Standalone: L-key (4-7/16" OAL) - [McMaster 6958A14](https://www.mcmaster.com/6958A14) |
| **`3mm` Metric Hex**<br><sub>Used on [#10](#ref-10) *(Keyblock adjustment)*</sub> | • 1/4" Bit: <br><sub>⚠️ Not recommended - recess is ~60 mm deep</sub><br><br>• Standalone: Long-reach hex driver *(≥70 mm shank)* - [Wera `05023110001`](https://www.amazon.com/s?k=Wera+05023110001) or L-key (5-3/16" OAL) - [McMaster 9766N47](https://www.mcmaster.com/9766N47) |
| **`8mm` Metric Hex** *(Phase 1 & 2)*<br><sub>Used on [#12](#ref-12) *(Legs & Lyre)*</sub> | • 1/4" Bit: [McMaster 7389A27](https://www.mcmaster.com/7389A27)<br><sub>⚠️ only if your 1/4" driver can handle the torque</sub><br><br>• Standalone: L-key (6-5/16" OAL) - [McMaster 6958A17](https://www.mcmaster.com/6958A17) |
| **`3/8"` & `7/16"` SAE Open-End**<br><sub>Used on [#8](#ref-8), [#9](#ref-9) *(Sostenuto linkage nuts)*</sub> | 1x thin-walled + 1x standard `3/8" × 7/16"` wrench *(or adjustable wrench)* - [Amazon (Capri Thin)](https://amazon.com/s?k=capri+thin+wrench+3/8+7/16) + Adjustable wrench |
| **Phillips `PH3`**<br><sub>Used on [#13](#ref-13) *(Underlever mounts)*</sub> | • 1/4" Bit: Standard `PH3` insert bit - [McMaster 5750A43](https://www.mcmaster.com/5750A43)<br>• Standalone: Standard `#3` Phillips screwdriver |

---


## 💭 Closing Thoughts

So overall, once you get the full picture, it's really not that bad. Yes, Steinway mixed SAE and metric fasteners and threw Pozidriv into the mix, but you don't need to overhaul your entire kit to handle it. Personally, I just carry a standalone 200mm Pozidriv screwdriver, a long 3mm hex driver, a few Allen keys (8mm, 4mm, and 9/64"), and a thin open-end wrench (since I already had an adjustable wrench and a #3 Phillips in my roll). It cost me a grand total of $35 or so!

Now, the Steinway's own manufacturer service guide I've seen says to use 8mm or 5/16" for the leg and lyre bolts, and 5/32" for the Sostenuto foot bracket. We naturally reach for 5/16" and 5/32" since it's intuitively familiar and nearly identical in size. I personally prefer using the exact metric match, though hey, it's up to you! Just keep in mind that lower-quality hex keys are often made slightly undersized to begin with, which can round out a screw recess over time. Since a 5/16" key (7.94mm) is already a hair smaller than 8mm, and leg and lyre bolts actually take decent torque, I'd really stick with a high-quality 8mm for those. And I will definitely stick with using a PZ2 screwdriver for the Pozidriv screws!

---

### Wait, There is more! 😉

---

## 📚 Addendum: A Quick Note on Phillips (ASME vs ISO 8764-1) & JIS

If you service both American and Japanese pianos, you have probably heard endless debate about US Phillips (ASME), International Phillips (ISO 8764-1), and Japanese (JIS) screwdrivers. Here is the short version: Japan officially harmonized the old JIS standard into ISO 8764-1 back in 2008, meaning modern ISO 8764-1 and modern Japanese drivers share the same precision tip geometry. That geometry hits the sweet spot at the bench, seating deeply into vintage and modern Yamaha or Kawai screws without bottoming out while still driving US Steinway ASME Phillips screws with zero slop.

The real catch is what sits on the shelf at Home Depot, Lowe's, Harbor Freight, or in random Amazon multi-packs. Most big-box and budget drivers are loosely ground to older US ASME specs (or no listed spec at all), so their tips tend to ride up or chew up shallow Japanese screw heads. Skip the hardware-store bargain bins and invest in a quality ISO 8764-1 driver from brands like **Vessel**, **Wiha**, or **Wera**. One good PH1/2/3 from those makers will cleanly handle every cross-head screw on both US and Japanese pianos (except Pozidriv, which still requires its own PZ driver).

If you service American, Japanese, and European pianos, you have probably heard plenty of debate over US Phillips (ASME), international Phillips (ISO 8764-1 / DIN ISO 8764-1), and Japanese (JIS) screwdrivers. In day-to-day bench work, major cross-recess standards are closely aligned in core geometry, and high-quality drivers built to JIS or ISO 8764-1 from reputable makers will handle standard PH screws across American, Japanese, and European instruments without issue.

The real catch is what sits on the shelf in bargain bins or generic multi-packs with sloppy tolerances, soft steel, or worn tips tend to ride up and chew up cross-head recesses—especially on softer piano hardware or tight spaces. Skip cheap, sloppily ground drivers and invest in well-made PH1, PH2, and PH3 drivers built to JIS or ISO 8764-1 from trusted brands like Vessel, Wera, or Wiha, paired with the right tip size and firm downward pressure.

| **US Phillips (ASME) vs. ISO 8764-1 / Modern JIS** |
| :---: |
| <img src="./images/asme_vs_iso_phillips.svg" alt="Cross-section comparison of US ASME Phillips vs ISO 8764-1 / Modern JIS screwdriver tip engagement"> |



