# CLAUDE.md

## Project Overview

**WiFrost gNB Configuration Tool** — a single-file, zero-dependency web application for calculating 5G NR gNodeB parameters. Given a frequency band, channel bandwidth, center frequency, and optimization goal, it outputs the Carrier ARFCN, channel range, and a ranked list of GSCN / SSB-ARFCN options.

Designed to be embedded in Notion or served as a standalone static HTML page.

---

## Repository Structure

```
arfcn-calculator/
├── index.html          # Entire application — HTML + embedded CSS + embedded JS
├── wifrost-logo.png    # Brand logo shown in the page header
└── README.md           # End-user documentation
```

There is **no build system, no package manager, no transpiler, and no test framework**. The application is a single 150-line HTML file. All changes are made directly to `index.html`.

---

## Architecture

The application is intentionally monolithic:

- **HTML** (lines 1–66, 148–150): static form structure with five inputs and an output `<div>`.
- **CSS** (lines 7–20): embedded `<style>` block; blue `#007BFF` primary color, max-width 600 px container.
- **JavaScript** (lines 67–147): one `<script>` block, one public function (`calculate()`).

### Band Parameters (`bandParams` object, line 68)

Lookup table keyed by band name. Each entry carries:

| Field | Meaning |
|---|---|
| `F_REF_Offs` | Frequency reference offset (MHz) — 2400 for sub-3 GHz bands, 3000 for C-band |
| `N_REF_Offs` | NR-ARFCN reference offset — 300000 or 600000 |
| `deltaF_Global` | Global frequency raster (0.015 MHz = 15 kHz) |
| `GSCN_base` | Base GSCN value (7499 for all supported bands) |
| `GSCN_raster` | GSCN frequency step (1.44 MHz) |
| `minFreq` / `maxFreq` | Valid center-frequency range for input validation (MHz) |

Supported bands: **n38**, **n41**, **n77**, **n78**, **B48**.

### Core Calculations

**Carrier ARFCN** (3GPP TS 38.104):
```
ARFCN = floor((centerFreq − F_REF_Offs) / deltaF_Global) + N_REF_Offs
```

**Channel edges**:
```
startFreq = centerFreq − bandwidth / 2
endFreq   = centerFreq + bandwidth / 2
```

**GSCN enumeration** (all integers in range, then filtered to those whose SSB frequency falls inside the channel):
```
startGSCN = ceil((startFreq − 3000) / GSCN_raster) + GSCN_base
endGSCN   = floor((endFreq  − 3000) / GSCN_raster) + GSCN_base

for gscn in [startGSCN .. endGSCN]:
    ssbFreq  = 3000 + (gscn − GSCN_base) × GSCN_raster
    ssbARFCN = floor((ssbFreq − F_REF_Offs) / deltaF_Global) + N_REF_Offs
```

**Optimization filtering** — top 5 results:
- Coverage → sort ascending by SSB frequency (lower = better coverage)
- Capacity  → sort descending by SSB frequency (higher = better throughput)

---

## Development Workflow

### Running the application

Open `index.html` directly in any modern browser — no server required:

```bash
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

Or serve with any static file server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

### Making changes

All code lives in `index.html`. Edit it directly; there is no compilation step.

### Testing

There is no automated test suite. Manual validation steps:

1. Open `index.html` in a browser.
2. Select band, bandwidth, enter a valid center frequency, pick an optimization goal, click **Calculate**.
3. Verify the Carrier ARFCN matches the formula above.
4. Verify channel range equals `centerFreq ± bandwidth/2`.
5. Confirm only GSCN options whose SSB frequency falls inside the channel are shown.
6. Test an out-of-range center frequency and confirm the error message names the correct band limits.
7. Test with an empty center frequency field and confirm the "fill in all fields" error appears.

### Committing

The repository uses plain git with no hooks or CI pipeline. Commit directly to the working branch and push:

```bash
git add index.html
git commit -m "Description of change"
git push -u origin <branch>
```

---

## Key Conventions

- **All application code stays in `index.html`**. Do not split into separate `.js` or `.css` files unless the project is explicitly migrated to a build system.
- **No external libraries**. The application has no CDN imports and no npm dependencies. Keep it that way.
- **Inline output is dynamic HTML**. Results are written via `outputDiv.innerHTML`. Be careful about XSS if any user-supplied strings are ever interpolated directly — currently all interpolated values are numeric/computed, which is safe.
- **Frequency values use 2 decimal places** (`toFixed(2)`) when displayed; ARFCN values are integers.
- **Color scheme**: primary `#007BFF`, hover `#0056b3`, error `#d9534f`, muted text `#666`.
- **Max-width layout** at 600 px — do not change this for the Notion-embed use case.

---

## Domain Glossary

| Term | Meaning |
|---|---|
| ARFCN | Absolute Radio Frequency Channel Number — integer index encoding a carrier frequency per 3GPP TS 38.104 |
| GSCN | Global Synchronization Channel Number — integer index for the SSB center frequency |
| SSB | Synchronization Signal Block — the periodic downlink burst UEs use to find and synchronize to the cell |
| gNB / gNodeB | 5G base station |
| NR | New Radio — the 5G radio access technology |
| n38 / n41 / n77 / n78 / B48 | 5G NR TDD frequency bands in the 2.5–4.2 GHz range |

---

## Extending the Application

### Adding a new band

1. Add an entry to `bandParams` in `index.html` (line 68 area) following the existing pattern.
2. Add a corresponding `<option>` to the `#freqBand` `<select>` (line 29 area).
3. Verify `F_REF_Offs` and `N_REF_Offs` match 3GPP TS 38.104 Table 5.4.2.1-1 for the new band.
4. Test with a known-good center frequency and compare computed ARFCN against a reference.

### Adding a new bandwidth option

Add an `<option>` to the `#bandwidth` `<select>` (line 39 area). No JS changes required.

### Changing the optimization logic

The filtering and sorting happens in the `filteredGSCN` assignment (line 120 area). The top-5 cap is `Math.min(5, gscnOptions.length)`.
