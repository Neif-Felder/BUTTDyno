# ButtDyno 🚗📱

> *The only dyno that’s always with you.*

**ButtDyno** is an iOS application that estimates vehicle horsepower using real-world GPS acceleration data, user-provided vehicle inputs, and live OBD2 telemetry — no dynamometer required.

🌐 [buttdyno.app](https://buttdyno.app) · **Status: Prototype / Active Development**

-----

## How It Works

Most dyno estimators guess. ButtDyno measures.

The core calculation is physics-first:

```
Force   = Mass × Acceleration        (F = ma)
Power   = Force × Velocity           (P = Fv)
HP      = Power ÷ 745.7              (unit conversion)
```

**Inputs:**

- 📍 GPS data — captures real acceleration during a pull
- ⚖️ Vehicle mass — entered by the user (curb weight + driver)
- 🔌 OBD2 telemetry — supplementary live data via Bluetooth dongle (RPM, MAF, boost, etc.)

**Output:**

- Estimated wheel horsepower
- Live gauges and data graphs
- *(Coming)* AI-backed build advice to help you reach a power goal

-----

## Tech Stack

|Layer                  |Technology                    |
|-----------------------|------------------------------|
|Platform               |iOS (Swift)                   |
|BT Communication       |CoreBluetooth                 |
|OBD2 Protocol          |ELM327 via BT dongle          |
|Location / Acceleration|CoreLocation + GPS            |
|AI Advice Engine       |Cloud-based *(in development)*|
|UI                     |SwiftUI                       |

-----

## Features

- [x] Vehicle mass + acceleration input
- [x] GPS-based acceleration recording
- [x] HP estimation from physics calculation
- [x] Live OBD2 Bluetooth connection
- [x] Gauge display
- [x] Data graphing
- [ ] OBD2 PID parsing for supplementary data *(in progress)*
- [ ] AI build advisor *(in development)*
- [ ] App Store release

-----

## Current Development Focus

The active challenge is parsing raw OBD2 PID responses from the ELM327 dongle and mapping them cleanly to usable Swift data models for real-time gauge display. The BT connection is established — the work is in reliable data translation across vehicle protocols (ISO 9141, CAN bus).

-----

## Background

ButtDyno started as a simple question: *what if you could dyno your car from your pocket?*

Professional dynos cost $100–$300 per pull. Dedicated dyno hardware is expensive and stationary. ButtDyno turns a pull on any road into a repeatable, data-backed HP estimate — with the goal of eventually telling you exactly what to do next to hit your power target.

-----

## Project Structure

```
ButtDyno/
├── App/
│   ├── Views/          # SwiftUI screens
│   ├── Models/         # Vehicle, session, OBD2 data models
│   ├── Services/
│   │   ├── BLEManager.swift       # CoreBluetooth OBD2 connection
│   │   ├── GPSManager.swift       # CoreLocation acceleration capture
│   │   └── HPCalculator.swift     # Physics calculation engine
│   └── Resources/
├── Renders/            # Product packaging and concept renders
└── README.md
```

-----

## Renders

<p float="left">
  <img src="Renders/buttdyno-render-1.jpg" width="300"/>
  <img src="Renders/buttdyno-render-2.jpg" width="300"/>
</p>

*CAD-designed product packaging concept — designed in Fusion 360*

-----

## License

Private / All Rights Reserved · © Neif Felder / Neif Design