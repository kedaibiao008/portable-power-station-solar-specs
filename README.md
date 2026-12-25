# Portable Power Station & Solar Panel MPPT Specs (Open Dataset)

Open, machine-readable JSON dataset (`solar-compatibility-data.json`) of verified MPPT solar input limits for **25 popular portable power stations** and electrical nameplate specifications (`Voc`, `Vmp`, `Imp`, `Isc`, temperature coefficients) for **20 third-party and OEM solar panels**.

- **Interactive Cold-Weather Voc & Wiring Checker**: [SolarPanelMatch](https://solarpanelmatch.com/) (`https://solarpanelmatch.com/`)
- **Live JSON Feed**: `https://solarpanelmatch.com/solar-compatibility-data.json`
- **Languages Supported on Web Tool**: English, Deutsch (`/de/`), 日本語 (`/ja/`)
- **License**: MIT

---

## Why Cold-Weather `Voc` Matters

Solar panel open-circuit voltage (`Voc`) increases as ambient temperature drops below the Standard Test Condition (STC) baseline of `25°C`:

```text
Cold Voc = Series Panels × Panel Voc(25°C) × (1 + (MinTempC - 25) × (TempCoeffPct / 100))
```

When a manufacturer does not publish an official `Voc` temperature coefficient, this dataset marks `temp_coeff_voc: null` (rather than fabricating a spec) and recommends a conservative monocrystalline fallback of `-0.35%/°C`.

Even when an array looks safe at room temperature, a freezing morning (`-10°C` / `14°F` or `-25°C` / `-13°F`) can push series `Voc` above a power station's hard MPPT ceiling and permanently damage the charge controller.

---

## Sample Power Station MPPT Limits (12 of 25)

| Power Station | Capacity | MPPT Voltage Window | Max Current | Max Solar Input | Input Port |
| :--- | :---: | :---: | :---: | :---: | :---: |
| EcoFlow DELTA 2 | 1024 Wh | 11–60 V | 15 A | 500 W | XT60i |
| EcoFlow DELTA 2 Max | 2048 Wh | 11–60 V | 15 A | 1000 W | XT60i |
| EcoFlow DELTA 3 Plus | 1024 Wh | 11–60 V | 15 A | 1000 W | XT60i |
| EcoFlow DELTA Pro | 3600 Wh | 11–150 V | 15 A | 1600 W | XT60i |
| EcoFlow DELTA Pro 3 | 4096 Wh | 11–150 V | 20 A | 2600 W | XT60i |
| EcoFlow RIVER 2 Pro | 768 Wh | 11–50 V | 13 A | 220 W | XT60i |
| EcoFlow RIVER 3 Plus | 286 Wh | 11–55 V | 13 A | 220 W | XT60i |
| Jackery Explorer 300 Plus | 288 Wh | 12–27 V | 5 A | 100 W | DC8020 |
| Jackery Explorer 500 | 518 Wh | 12–30 V | 7 A | 100 W | DC7909 |
| Jackery Explorer 1000 v2 | 1070 Wh | 11–60 V | 10.5 A | 400 W | DC8020 |
| Jackery Explorer 1000 Plus | 1264 Wh | 12–60 V | 11 A | 800 W | DC8020 |
| Jackery Explorer 2000 v2 | 2042 Wh | 11–60 V | 12 A | 400 W | DC8020 |

Full verified specifications for all 25 stations (including multi-tier current limits such as Anker SOLIX C1000 32V and Jackery Explorer 1000 v2 16V) and all 20 solar panels are included in [`solar-compatibility-data.json`](./solar-compatibility-data.json).

---

## Use Cases

- Checking 3rd-party solar panels (Renogy, BougeRV, Rich Solar, Harbor Freight, EcoFlow, Bluetti, Jackery) against portable power stations
- Series vs. parallel (`1S1P`–`4S1P`) cold-weather over-voltage safety checks
- Calculating copper wire gauge (`AWG` / `mm²`) voltage drop and inline DC fusing for 3+ parallel strings
- Interactive visual wiring diagrams & outage runtime estimation: https://solarpanelmatch.com/

## Corrections & Updates

Spot a firmware revision or updated nameplate spec? Open an issue or reach out at `hello@solarpanelmatch.com`. Always double-check your exact hardware revision manual and verify DC polarity with a multimeter before connecting.
