# Cernanol 2060 — Lunar Gravity Energy Storage

Real-time 3D simulation (Three.js / WebGL) of a gravity energy storage plant on the rim of a small crater at the lunar south pole. Four 9,000 t sintered-regolith weights are raised in 150 m shafts to store energy and lowered under generator braking to deliver it. No water, pipes or turbines.

- 4 units: 12 m × 150 m shafts, 10 m × 46 m weights, 100 m travel, 25 m headframes, 6 wire ropes each
- Stored ~1.63 MWh, delivered 1.5 MWh (500 kW for 3 h), ~92% discharge and ~85% round-trip efficiency
- Charging: ~176 kW for 10 h (2.8 mm/s); discharge: 9.3 mm/s
- Physics check: a ghost weight in real-time free fall (1.62 m/s², 18 m/s after ~11 s)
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
