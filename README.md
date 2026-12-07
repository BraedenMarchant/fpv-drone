# Custom FPV Drone: Flight Controller & ESC Design

An ongoing project to build an FPV drone from the ground up. It started with an off-the-shelf flight controller, and the goal is to fly on a **flight controller and ESCs I designed myself**.

| Generation | Description | Status |
|---|---|---|
| **Gen 1** | 75 mm whoop on an off-the-shelf Betaflight 5-in-1 flight controller, 3D-printed frame | ✅ Built |
| **Gen 2** | 2.5" quad with a **custom STM32F405 flight controller** and a custom carbon-fibre frame | 🛠️ Schematic in progress |
| **Gen 3** | **Custom brushless ESC** built around the STM32G070 + DRV8323S | 🛠️ Schematic in progress |

---

## Gen 1: 75 mm whoop

<p align="center">
  <img src="images/gen1-drone.jpg" width="420" alt="Gen 1 75 mm FPV drone">
</p>

A first build to learn the full FPV system before designing my own electronics. I assembled and soldered every component (motors, camera, VTX antenna, flight controller) and 3D printed the ducted frame.

<p align="center">
  <img src="images/gen1-soldering-1.jpg" width="32%" alt="Soldering motors to the flight controller">
  <img src="images/gen1-soldering-2.jpg" width="32%" alt="Flight controller wiring">
  <img src="images/gen1-frame-slicer.jpg" width="32%" alt="Frame in the slicer">
</p>

## Gen 2: Custom flight controller (STM32F405)

<p align="center">
  <img src="images/fc-schematic.png" width="700" alt="Flight controller schematic (work in progress)">
</p>

A flight controller for analog FPV, designed in KiCad 8:

| Subsystem | Part | Purpose |
|---|---|---|
| MCU | **STM32F405RGT6** (LQFP-64) + crystal | Flight control loop, sensor and peripheral interfaces |
| IMU | **ICM-42688-P** | 6-axis gyro and accelerometer |
| OSD | **AT7456E** | On-screen display overlaid on the analog camera feed (CAM in → VTX out) |
| Blackbox | **W25Q128JV** (16 MB SPI flash) | Flight data logging for tuning |
| Power | **TPS54202** buck regulator | Battery → 5 V rail |
| | **AP2112K-3.3**, **LP5907-3.3** (low-noise) | 3.3 V rails |
| USB | USB-C + **USBLC6-2SC6** ESD protection | Configuration and firmware flashing |

**Next steps:** finish the schematic review, then PCB layout, fabrication, bring-up and first flight.

## Gen 3: Custom ESC (STM32G070 + DRV8323S)

A brushless motor ESC built around the **STM32G070CB** MCU and TI's **DRV8323S** three-phase smart gate driver, with built-in current-sense amplifiers. The schematic is in progress in [`esc/`](esc).

---

## Repository layout

```
fpv-drone/
├── flight-controller/   # KiCad project: FC_V1 (schematic in progress, layout not started)
├── esc/                 # KiCad project: ESC_V1 (schematic in progress)
├── libraries/           # Symbols, footprints and 3D models for AT7456E, ICM-42688-P, DRV8323S
└── images/
```

Each KiCad project has a `sym-lib-table` pointing at `../libraries`, so the projects open on any machine without path changes. The symbols, footprints and 3D models in `libraries/` were downloaded from online component libraries.

## What I'm learning

- Choosing parts for a flight controller: gyro, OSD, power tree, ESD protection
- Designing a clean power supply for a noisy, high-current system
- Brushless motor driver design: gate drivers, current sensing, MOSFET selection
- Taking a design from an off-the-shelf reference to a custom board
