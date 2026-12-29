<p align="center">
  <img src="assets/logo.png" width="520" alt="StellaREAT logo: procedural star generator for Blender">
</p>

<h3 align="center">Free procedural star generator extension for Blender 5.1+</h3>

<p align="center">
  <a href="https://github.com/rkayswiss/stellareat/releases/tag/v0.3.0"><img src="https://img.shields.io/badge/release-v0.3.0%20beta-f59e0b?style=flat-square" alt="Release v0.3.0 beta"></a>
  <a href="https://github.com/rkayswiss/stellareat/releases"><img src="https://img.shields.io/github/downloads/rkayswiss/stellareat/total?style=flat-square&color=f6b94e" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Blender-5.1%2B-e87d0d?style=flat-square" alt="Blender 5.1+">
  <img src="https://img.shields.io/badge/license-GPL--3.0--or--later-22c55e?style=flat-square" alt="GPL 3.0 or later">
</p>

<p align="center">
  <a href="https://github.com/rkayswiss/stellareat/releases/download/v0.3.0/stellareat-0.3.0.zip?repository=https%3A%2F%2Frkayswiss.github.io%2Fstellareat%2Fdownload%2Findex.json&amp;blender_version_min=5.1.0"><strong>Download Beta 0.3.0</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://rkayswiss.github.io/stellareat/"><strong>Website &amp; Gallery</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.youtube.com/shorts/npkbqxS6pYc"><strong>Watch on YouTube</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/rkayswiss/planetareat"><strong>Sister Add-on: PlanetaREAT</strong></a>
</p>

<p align="center">
  <img src="assets/hero.webp" width="100%" alt="Signature orange star with boiling plasma, corona streamers and 3D plasma arcs">
</p>

> [!WARNING]
> **Public Beta (v0.3.0):** It can still have bugs, and settings may change before version 1.0. Save your scene before you try it.

---

## Overview

Pick a spectral class (`O`, `B`, `A`, `F`, `G`, `K` or `M`), press one button, and a complete star stands in your Blender scene: boiling plasma, sunspots, a corona, 3D plasma arcs that move, and a matching lamp that lights everything around it.

StellaREAT started with the star of **[The Meridian](https://rkayswiss.github.io/the-meridian/)** and is the sister extension of **[PlanetaREAT](https://github.com/rkayswiss/planetareat)** (procedural planets). It is free, open source (`GPL-3.0-or-later`), and once installed works completely offline.

## Video Demo

* **[Watch the StellaREAT Short on YouTube](https://www.youtube.com/shorts/npkbqxS6pYc)**
* **[View animation clips & full gallery](https://rkayswiss.github.io/stellareat/gallery/)** on the official page

---

## Key Features

* **7 Spectral Classes + Signature Preset:** From hot blue `O` and `B` stars to white `A`, pale `F`, golden `G`, orange `K` and red `M` dwarfs (plus the Signature star of The Meridian). Crafted for film with deeper colors and brighter coronas than raw real-world exposures.
* **Close enough to land on:** Dynamic detail scaling lets the camera fly from a full disc down to just above the boiling surface. Includes one-click cameras for the edge or over the surface.
* **Simple & Custom Modes:** Simple mode covers class, activity, size, detail and seed. Custom mode unlocks every knob, all editable after creation:
  * **3D Plasma Arcs:** Count, height, width, thickness, variation, sway and an eruption slider.
  * **Surface & Spots:** Turbulence, granules, spot size/count and bright surrounding veins.
  * **Corona & Halo:** Brightness, reach, heat and streamers.
  * **Keyframe-free Animation:** Individual speeds per layer, rotation, or freeze everything.
  * **Independent Seeds:** Reproducible stars with separate seeds for spots and arcs.
* **Custom Colors & Gradients:** Independently tint surface, spots, edge, corona, arcs and halo.
* **Built-in Physically Attenuated Lamp:** Every star brings a matching light whose falloff naturally creates realistic crescents on nearby planets (including PlanetaREAT worlds).

---

## Experimental build

**[StellaREAT 0.4.0-exp.1](https://github.com/rkayswiss/stellareat/releases/tag/v0.4.0-exp.1)** is an early preview with neutron stars, pulsars and magnetars, a glare for all stars, and an experimental generator with finer plasma and eruptions you can place by hand. The look of these new parts can still change, so keep using the Beta for scenes that have to stay the same. Install it from disk, it does not update itself. [Test results](https://rkayswiss.github.io/stellareat/#experimental-tests)

---

## Requirements & Compatibility

### Tested with
* **Windows** with Blender **5.1** and **5.3**
* **Cycles** (NVIDIA GPU and CPU)
* **Eevee** (Cycles gives the best picture; Eevee comes close)
* **Workbench** (plain preview only)

### Not tested yet / Unsupported
* macOS and Linux (not tested yet)
* AMD and Intel GPUs (not tested yet)
* Third-party render engines such as Octane or Redshift (not supported)

> [!TIP]
> **Eevee "Shadow buffer full" warning:** When close to a star, shadows in your scene can go missing. Open **Render Properties > Performance > Memory** and set **Shadow Pool** to **`1 GB`**.

---

## Install

Requires **Blender 5.1 or newer**.

1. **Drag and drop (recommended, with auto-updates):** Open Blender and drag the [StellaREAT 0.3.0 download link](https://github.com/rkayswiss/stellareat/releases/download/v0.3.0/stellareat-0.3.0.zip?repository=https%3A%2F%2Frkayswiss.github.io%2Fstellareat%2Fdownload%2Findex.json&amp;blender_version_min=5.1.0) from your browser into the Blender window. On the first drag, Blender asks to add the extension repository (where you can enable update checks). Drag the link in once more and confirm with **Enable Add-on** checked.
2. **Install from disk:** Download the ZIP above and leave it packed. Open **Edit > Preferences > Add-ons**, click the small top-right menu arrow, and choose **Install from Disk**. *(No automatic updates with this method.)*

Press `N` in the 3D Viewport, open the **StellaREAT** tab, press **Create Star**, and switch the viewport shading to **Rendered**.

---

## Screenshots

<p align="center">
  <img src="assets/classes.webp" width="100%" alt="All seven spectral classes O through M plus the Signature star">
  <br><sub>All seven spectral classes (O, B, A, F, G, K, M) and the Signature star.</sub>
</p>

<table>
  <tr>
    <td width="50%"><img src="assets/edge.webp" alt="Close view of star edge with huge 3D plasma arcs"><br><sub><b>Real 3D arcs:</b> Edge of the Signature star</sub></td>
    <td width="50%"><img src="assets/giant.webp" alt="View across giant star surface toward sunspot"><br><sub><b>Surface detail:</b> Over a 1 km radius star</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/arcs.webp" alt="Nine variations of plasma arcs on the same star"><br><sub><b>Arc controls:</b> One star, nine arc settings</sub></td>
    <td width="50%"><img src="assets/golden-arcs.webp" alt="Deep blue star with golden plasma arcs"><br><sub><b>Custom colors:</b> Blue star with golden arcs</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/nebula.webp" alt="Violet star surface below a pink and cream arc"><br><sub><b>Gradients:</b> Nebula preset close-up</sub></td>
    <td width="50%"><img src="assets/planet.webp" alt="Golden star lighting a nearby planet crescent"><br><sub><b>Scene lighting:</b> Only the star lamp lights the planet</sub></td>
  </tr>
</table>

---

## License & Contact

* **License:** `GPL-3.0-or-later`. Anything you render with StellaREAT is completely yours.
* **Bug reports & feedback:** Reach out on [Instagram (@reatkay)](https://www.instagram.com/reatkay) with your Blender version and GPU.
* **Series & ecosystem:** [The Meridian](https://rkayswiss.github.io/the-meridian/) &middot; [YouTube (@TheMeridian3D)](https://www.youtube.com/@TheMeridian3D) &middot; [PlanetaREAT](https://github.com/rkayswiss/planetareat)
