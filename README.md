# stommel
Stommel charts!

# `phenomena.csv` Schema Reference

This document describes the columns used by the **OpenSpace Stommel & Ocean Depth Navigator** (`bgc.html`). Each row represents a single oceanographic phenomenon or model displayed across both plots.

---

## Quick Tips for Editing on GitHub
* **Drafting entries:** Set `display` to `false` to hide a row while you are still working on it.
* **Multi-line labels:** Use the pipe character `|` inside `lines` to force line breaks on the top Stommel plot (e.g., `Microbial growth|& metabolism`).
* **Commas inside text:** If a label contains a comma, wrap that field in double quotes (e.g., `"1, 2: Proteome|allocation"`).

---

## Column Definitions

| Column | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `display` | Boolean | Yes | **Strict check:** Only `true` (case-insensitive) displays the phenomenon. Any other value hides it. |
| `name` | String | Yes | Full display name shown in the hover readout pills. |
| `category` | Enum | Yes | One of: `biological`, `physical`, `coupled`, or `models`. Controls color styling and legend toggles. |
| `scaleCenter` | Number | Yes | Vertical center of the ellipse on the **top Stommel plot**, in `log10(meters)` (range `-6` to `9`). |
| `scaleRy` | Number | Yes | Vertical radius (half-height) of the ellipse on the **top Stommel plot**, in `log10(meters)`. |
| `lines` | String | No | Label text drawn inside the top ellipse. Use `\|` for line breaks. Defaults to `name` if omitted. |
| `labelOffsetY` | Number | No | Vertical label nudge inside the top ellipse in `log10(meters)` (default `0`). |
| `t1`, `d1` | Number | Yes | **Corner 1** of the quadrilateral on the **bottom depth plot** (`t` in `log10(seconds)`, `d` in meters). |
| `t2`, `d2` | Number | Yes | **Corner 2** (`log10(seconds)`, meters). |
| `t3`, `d3` | Number | Yes | **Corner 3** (`log10(seconds)`, meters). |
| `t4`, `d4` | Number | Yes | **Corner 4** (`log10(seconds)`, meters). |
| `gradType` | Enum | No | Gradient fill style for the bottom quadrilateral (see table below). Default: `linear`. |
| `gradAngleDeg` | Number | No | Direction of the gradient in degrees (`0°` = left→right in time, `90°` = top→bottom in depth, `180°` = right→left, `270°` = bottom→top). Default: `90`. |

> **Note on Top-Plot Width:** The top ellipse's horizontal center (`cx`) and horizontal radius (`rx`) are **automatically computed** from the minimum and maximum time values (`t1`–`t4`) of its quadrilateral in the bottom plot.

---

## Gradient Options (`gradType`)

| Value | Visual Behavior | Typical Use Case |
| :--- | :--- | :--- |
| `linear` | Smooth linear fade from opaque at the start of the angle vector to transparent at the end. | Processes strongest near the surface (`90°`) or at depth (`270°`). |
| `log` | Logarithmic falloff sampled across multiple stops—holds intensity strongly near the start before tapering off quickly. | Exponentially decaying signals like light-driven processes or surface-forced mixing. |
| `reflected` | **Opaque at both ends, transparent in the middle.** | Processes concentrated at boundaries—for example, **diel vertical migration** (peak presence at surface and daytime depth, passing quickly through the middle). |
| `center` | **Opaque in the middle, transparent at both ends.** | Features centered around a specific depth horizon or timescale core. |

---

## Reference Values

### Time (`log10(seconds)`)
| Landmark | Seconds | `log10(seconds)` |
| :--- | :---: | :---: |
| 1 Second | `1` | `0.00` |
| 1 Minute | `60` | `1.78` |
| 1 Hour | `3600` | `3.56` |
| 1 Day (24h) | `86400` | `4.94` |
| 1 Week | `604800` | `5.78` |
| 1 Month | `2629800` | `6.42` |
| 1 Year | `31557600` | `7.50` |
| 1 Decade | `315576000` | `8.50` |
| 1 Century | `3155760000` | `9.50` |

### Spatial Scale (`log10(meters)`)
| Scale | `log10(meters)` |
| :--- | :---: |
| `1 µm` | `-6` |
| `1 mm` | `-3` |
| `1 m` | `0` |
| `1 km` | `3` |
| `100 km` | `5` |
| `1 R_E (6,371 km)` | `6.80` |
| `1M km` | `9` |
