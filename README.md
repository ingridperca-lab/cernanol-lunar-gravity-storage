# Cernanol 2060 — Lunar Gravity Energy Storage

Real-time 3D simulation (Three.js / WebGL) of a gravity energy storage plant on the rim of a small crater at the lunar south pole. Eight ~37,300 t sintered-regolith weights are raised 25 m in shafts through 4:1 pulley blocks to store energy, and lowered under generator braking to deliver it. No water, pipes or turbines.

Site layout along the rim: **solar field → Pininfarina TL-40 fission reactor → 8 gravity storage units**. The TL-40 (~400 kWe) sits between the solar field and the plant and powers the units.

- 8 units: 23 m × 82 m shafts, 20 m × 47.5 m weights, **25 m travel**, 25 m headframes
- **4:1 pulley blocks** (crown block + travelling block, 6 ropes × 4 falls = 24 falls): the rope at the drum still moves 100 m and pulls ~15 MN, so the winch drums, gearboxes and 150 kW motor-generators are the same as in the 100 m design
- Weights: 8 × ~37,300 t (~298,000 t in total). A 4× shorter drop needs ~4× the mass (E = m·g·h), plus ~3% to cover the extra sheave losses
- Stored ~3.36 MWh, delivered 3.0 MWh (1,000 kW for 3 h), ~89% discharge and ~80% round-trip efficiency
- Charging: ~3.76 MWh at ~376 kW over 10 h, from the reactor plus surplus solar
- Weight speed 2.3 mm/s down / 0.7 mm/s up (rope at the drum: 9.3 / 2.8 mm/s)
- Physics check: a ghost weight in real-time free fall (1.62 m/s², 9.0 m/s after ~5.6 s)
- Six-shot cinematic camera sequence, shaft and machine-house cutaways, HUD labels, time-lapse counter

## Controls

| Key | Action |
| --- | --- |
| C / D | Charge / Discharge |
| X | Toggle cutaway |
| P | Toggle physics check |
| L | Toggle labels |
| Space | Toggle cinematic / free camera |
| H | Hide interface |

## Run locally

```powershell
pwsh -File serve.ps1 -Port 8081
```

Then visit http://localhost:8081.
