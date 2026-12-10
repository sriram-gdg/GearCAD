# ⚙️ GearCAD — Parametric Gear Engineering Simulator & CAD Sheet Generator

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-2ea44f?style=for-the-badge&logo=github)](https://sriram-gdg.github.io/GearCAD/)
[![Standards](https://img.shields.io/badge/Standards-ISO_53_%7C_ISO_21771_%7C_ISO_1328--1_%7C_ISO_128-0284c7?style=for-the-badge)](#engineering-standards--formulas)
[![Architecture](https://img.shields.io/badge/Zero_Dependencies-Single_HTML_File-f59e0b?style=for-the-badge)](#architecture--tech-stack)

**GearCAD** is a browser-based, zero-dependency mechanical engineering simulator and CAD generator for **Spur and Helical Involute Gears**. Built as a self-contained web application, it calculates and verifies complete gear terminology, tolerances, inspection dimensions, and operating forces—while simultaneously rendering an interactive **2D Involute Blueprint**, a **3D WebGL CAD model**, and a standardized **ISO A2 2D Engineering Drawing Sheet**.

🔗 **Launch Live Web App:** [https://sriram-gdg.github.io/GearCAD/](https://sriram-gdg.github.io/GearCAD/)

---

## ✨ Key Features

### 1. Dual Operating & Terminology Modes
* **Gear Pair | Single Gear Mode:** Switch seamlessly between full two-gear meshing analysis (pinion & wheel) and standalone single-gear geometry, machinist inspection, and manufacturing specification.
* **Standard Spur Table | ISO Helical Terminology:** Toggle real-time labels and symbols between standard mechanical textbook spur-gear nomenclature ($m, z, \alpha, d, d_a, d_f, h_a, h_f, p, s, a$) and full ISO 21771 / DIN 3960 helical terminology ($m_n, m_t, \alpha_n, \alpha_t, \alpha_w, d_{w1}, a_0, a_w$).
* **Unrestricted Custom Numeric Inputs:** Enter any physically valid gear parameters (e.g., heavy-duty $m_n = 20\text{ mm}$, $z = 6\text{–}1000$, or high torque loads) directly without slider clamping; paired sliders expand dynamically to match.

### 2. Three Synchronized CAD & Visualization Viewports
* **📐 2D Involute Blueprint:** Animated involute tooth engagement with Play/Pause, variable speed ($0.25\times, 1\times, 2\times$), toggleable Pitch ($d$), Base ($d_b$), Tip ($d_a$), Root ($d_f$), and Operating circles, Line of Action overlay, and a zoomed single-tooth geometry inset.
* **🧊 3D WebGL CAD Viewport:** Powered by Three.js (`r128`) with 360° `OrbitControls`, procedural helical tooth lofting ($\Delta\theta(z) = \frac{z \cdot \tan\beta}{r}$), real-time 3D counter-rotation meshing, pitch cylinders, wireframe overlay, and Siemens NX-style matte solid color presets against flat CAD backgrounds.
* **📄 ISO A2 (594 × 420 mm) 2D Engineering Sheet:** Live preview of a standardized ISO 128 First-Angle production drawing featuring a Front View with Datum Axis `A`, a hatched Full Section View (`Section A-A` per ISO 128-50), Standard Manufacturing & Drawing Notes, Title Block, and a 5-category Gear Data & Manufacturing Specifications Block.

### 3. Direct Browser CAD & Data Exports
* **Export DXF (ISO A2):** Generates and downloads a standard ASCII `.dxf` drawing (`$INSUNITS = 4`, millimeters) with proper ISO 128 layers (`BORDER`, `VISIBLE`, `THIN`, `CENTERLINE`, `ANNOTATION`, `TEXT`) ready for AutoCAD, LibreCAD, FreeCAD, or `ezdxf`.
* **Export STL:** Generates and downloads a 3D `.stl` mesh directly from the WebGL viewport for 3D printing or CAD inspection.
* **Export CSV / Print Sheet:** Exports all calculated geometry, tolerances, ISO 1328-1 accuracy grades, and metallurgy specifications to `.csv` or print-ready sheet layouts.

---

## 📊 Engineering Standards & Calculations

GearCAD computes and validates parameters across five standardized engineering categories:

| Category | Parameters & Symbols | Governing Standards / Formulas |
| :--- | :--- | :--- |
| **Basic Tooth Geometry** | Normal & transverse module ($m_n, m_t$), teeth ($z_1, z_2$), pressure angle ($\alpha_n, \alpha_t$), helix angle ($\beta$), profile shift ($x_1, x_2$) | ISO 53 basic rack, $m_t = m_n / \cos\beta$, $\tan\alpha_t = \tan\alpha_n / \cos\beta$ |
| **Reference Diameters & Depths** | Pitch ($d$), base ($d_b$), tip ($d_a$), root ($d_f$), addendum ($h_a$), dedendum ($h_f$), whole depth ($h$), circular & base pitch ($p_t, p_b$), face width ($b$) | ISO 21771 / DIN 3960, ISO tip-shortening $k$-factor, undercut & pointed-tip checks |
| **Inspection & Accuracy Grades** | Circular tooth thickness ($s$), span measurement ($W_k$ over $k$ teeth), over-pin measurement ($M$ with custom/auto pin $D_p$), ISO quality grades (Grades 4–10) | ISO 1328-1 / DIN 3962 tolerances ($F_\alpha, F_\beta, f_{pt}, F_p, F_r$) |
| **Mating Gear & Loads** | Reference & operating center distance ($a_0, a_w$), operating backlash ($j_n$), contact ratios ($\varepsilon_\alpha, \varepsilon_\gamma$), power ($P$), tangential/radial/axial forces ($F_t, F_r, F_a$) | Operating pitch cylinder force & contact ratio analysis |
| **Metallurgy & Processing** | Alloy presets (`20MnCr5`, `16MnCr5`, `42CrMo4`, `EN24`, `C45`), surface/core hardness (`HRC`), effective case depth (`CHD` at `550 HV1`), roughness ($R_a$), NDT | ISO 2639, ISO 4287, ISO 14104 (100% MPI & Nital Etch) |

---

## 🛠️ Architecture & Tech Stack

* **HTML5 / Vanilla JavaScript (ES6+)** — Parametric ISO 21771 / DIN 3960 math engine & procedural ASCII DXF/STL exporters
* **SVG** — High-precision 2D involute tooth generation and ISO A2 vector sheet rendering
* **Three.js (`r128`) & OrbitControls** — Hardware-accelerated 3D WebGL gear lofting and meshing simulation
* **Tailwind CSS** — Responsive dark-blueprint CAD workstation layout

---

## 📄 License & Copyright

© 2026 **Sriram**. All rights reserved.
