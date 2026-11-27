# GB.Torque PRO (`gbtorque-app`)

Web interface and Progressive Web App (PWA) for **GBTorque (Gearbox Torque Analyzer)** — a Sucker Rod Pumping Unit Gearbox Load, Counterbalance & Kinematic Analysis tool (`v3.0.0`).

---

## Overview

GB.Torque PRO helps production and artificial-lift engineers analyze surface pumping unit gearbox loading and determine the exact counterweight adjustments required to balance a beam pumping unit.

Engineering calculations and license verification are performed server-side via a Cloudflare Worker (`WORKER_URL` in `index.html`), while the browser client handles dynamometer parsing, unit/counterweight selection, interactive charting, print-ready reporting, and offline caching.

---

## Features

### 1. Full Analysis (`🔧 Full Analysis`)
- **Dynamometer File Import**: Supports `.dat` and `.dyn` surface dynamometer card files with automatic format detection:
  - **Lufkin Automation / SAM** (`.dat`)
  - **NOLEN Well Analyzer** (`.dat`)
  - **Lufkin Industries "Both Cards"** (`.dat`, extracts the 200-point surface card)
  - **`.dyn`** coordinate-pair format (`position, load` + trailing SPM/stroke metadata)
- **Clean-Slate Upload Behavior**: Uploading a new `.dat`/`.dyn` file resets all prior Full Analysis inputs, charts, and results.
- **Upstroke / Downstroke Splitting**: Computes Peak Load, Min Load, and builds sorted upstroke/downstroke lookup tables.
- **Unit & Counterbalance Setup**:
  - Auto-matches the file's stroke length to the selected pumping unit's available crank radii (`R`).
  - Supports `CW (+1)` and `CCW (-1)` crank rotation and dual-side existing counterweight configurations.
- **360° Gearbox Torque & Power Results**:
  - Current vs. Optimized Gearbox Loading (`%` of Gearbox Rating)
  - Cyclic Load Factor (`CLF`)
  - CBE-Optimized Moment (`M_optimized`) & Existing Counter Moment (`M`)
  - Polished Rod Work (`ft-lbf`), Polished Rod Power (`hp`), and Estimated Motor Power (`hp`)
- **Interactive Charts** (HTML5 Canvas with desktop hover and mobile touch crosshairs/tooltips):
  - **Load vs. Position (Dynamometer Card)** with Permissible-Up (`Perm-Up`) and Permissible-Down (`Perm-Dn`) load boundaries
  - **Net Torque vs. Crank Angle** comparing `GB Current`, `GB Optimized`, `CBE-Existing`, `Well Load`, and `GB Rating`
- **Counterweight Movement Calculator**: Calculates exact Side 1 / Side 2 counterweight movement (auto-split or manual Side 1 override) to achieve optimal balance.
- **Print-to-PDF Report**: Light, ink-friendly `@media print` stylesheet triggered from the Results Dashboard.

### 2. Quick CBE Estimator (`⚡ Quick CBE Estimator`)
- Standalone workflow requiring **no dynamometer file**.
- Estimates **Effective CBE** and **Equivalent Moment (`M_ic`)** from only **Unit Size**, **Stroke Length**, **PPRL** (Peak Polished Rod Load), and **MPRL** (Minimum Polished Rod Load), along with recommended counterweight movements.

### 3. Per-Client Isolated Databases & Branding
- License keys follow the convention `<PREFIX>-<key>` (for example: `CMS-...`, `KPC-...`, `TST-...`).
- When a valid key prefix matches a file in `GbtSrc/`:
  - **Database**: `GbtSrc/<PREFIX>-units.json` is loaded and **replaces** the default unit list (default units are cleared rather than merged, keeping client databases isolated). If the client JSON omits `counterweights`, the default counterweight set is retained.
  - **Company Logo**: `GbtSrc/<PREFIX>-logo.png` is loaded in the top-right header, falling back to `GbtSrc/company-logo.png` if no client logo exists.
- If no per-client database exists (or the key has no hyphen), the app falls back to `GbtSrc/units_pro.json` / `GbtSrc/database.json` or the built-in `EMBEDDED_DB`.

### 4. Licensing & GRod Suite Integration
- Managed in the `ℹ️ Help` tab (`Check License` performs a read-only quota check; `Full Analysis` file uploads and `Quick CBE` calculations validate and consume quota server-side).
- Shares license state with GRod Suite via `localStorage` (`gbLicenseKey` and `grod.license.v1`).

### 5. Hidden Admin Panel
- **Open**: `Ctrl + Click` the header title on desktop, or **3-second long-press** on mobile (password-protected).
- **Capabilities**:
  - Add custom units, strokes, and counterweights to the live session.
  - Import or export `database.json`.
  - Inspect and export the 360° row-by-row **Torque Analysis Debug Table** (`torque_debug.csv`).

### 6. PWA & Offline Support
- Configured with `manifest.json` and `sw.js` (`gbtorque-pro-v1.0.0`).
- Uses a **network-first** strategy for HTML/JS/CSS/JSON and a **cache-first** strategy for static image assets, with automatic install prompts on supported browsers and iOS instructions.

---

## Repository Structure

```text
GBtorque_GS-main/
├── index.html                  # Single-page application (UI, parsers, charts, client logic)
├── manifest.json               # PWA web app manifest
├── sw.js                       # Service worker for offline caching & updates
├── icon.png                    # App icon
├── icon-192.png                # PWA icon (192x192)
├── icon-512.png                # PWA icon (512x512)
├── README.md                   # Project documentation
└── GbtSrc/                     # Static assets & per-client unit databases
    ├── CMS-units.json          # CMS client unit, stroke & counterweight database
    ├── CMS-logo.png            # CMS header logo
    ├── KPC-units.json          # KPC client unit, stroke & counterweight database
    ├── KPC-logo.png            # KPC header logo
    ├── TST-units.json          # TST test client database (single unit: C-456)
    ├── TST-logo.png            # TST test client header logo
    ├── company-logo.png        # Default fallback company logo
    ├── header-logo.png         # Main app header logo
    ├── four-bar-linkage.png    # Four-bar linkage geometry reference diagram
    ├── favicon.png             # Browser favicon
    └── icon*.png               # App icon assets
```

---

## Client Unit Database Schema (`GbtSrc/<PREFIX>-units.json`)

Each client database file contains `units`, `strokes`, and (optionally) `counterweights` arrays:

```json
{
  "units": [
    {
      "unitKey": "C-456",
      "unitDesc": "C-456D-256-120",
      "gbRating": 456000,
      "structLoad": 25600,
      "beam": 146,
      "A": 155,
      "P": 132,
      "C": 111.07,
      "I": 111,
      "K": 175.6,
      "crankType": "8495B",
      "crankEffect": 324456,
      "crankLength": 96,
      "B_Unbal": 55
    }
  ],
  "strokes": [
    { "unitKey": "C-456", "strokeLength": 120, "R": 42 }
  ],
  "counterweights": [
    { "cwType": "1RO", "weight": 2075, "armLength": 52 }
  ]
}
```

### Adding a New Client
1. Add `GbtSrc/<PREFIX>-units.json` following the schema above (where `<PREFIX>` is uppercase, matching the part before `-` in the license key).
2. Add `GbtSrc/<PREFIX>-logo.png` for the client's header logo.
