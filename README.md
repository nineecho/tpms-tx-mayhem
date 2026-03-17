# TPMS TX — PortaPack Mayhem

A TPMS (Tire Pressure Monitoring System) sensor programming tool for the **HackRF PortaPack H4M+** running [Mayhem firmware](https://github.com/portapack-mayhem/mayhem-firmware). Allows automotive shop technicians to perform TPMS sensor relearn procedures without proprietary tooling.

> ⚠️ **For authorized use only.** Use this tool only on vehicles you own or have explicit permission to service. RF transmission must comply with local laws and regulations.

---

## What It Does

Modern vehicles require TPMS sensors to be programmed to the ECU after replacement. This tool handles that relearn procedure by transmitting correctly encoded sensor packets at the correct frequency and protocol for the vehicle.

**Supports 3 protocols across 15 manufacturers:**

| Protocol | Modulation | Frequency | Vehicles |
|----------|-----------|-----------|----------|
| Schrader | ASK/OOK | 315 MHz | Toyota trucks, Ford trucks, Nissan, Dodge, Jeep, Ram, Hyundai, Kia, Honda 2018+, Chevy/GM trucks |
| Continental | FSK | 433 MHz | BMW, Mercedes, Chrysler 2012+, Ford Car/CUV 2015+, Chevy/GM Car/CUV 2016+ |
| Pacific | FSK | 315 MHz | Subaru, Honda pre-2018, Toyota Car/CUV pre-2020 |

The app automatically resolves the correct protocol, frequency, and CRC parameters from the vehicle make, model type, and year — no manual lookup required.

---

## Hardware Required

- **HackRF PortaPack H4M+** (this firmware is built and tested on the H4M+)
- Compatible with H1/H2 but untested on those platforms
- 315 MHz or 433 MHz antenna appropriate for TPMS frequencies

---

## Installation — 3 Steps, No Terminal Required

### Step 1 — Download the firmware

Go to the [**Releases**](https://github.com/nineecho/tpms-tx-mayhem/releases) page and download the latest:
```
portapack-mayhem_OCI.ppfw.tar
```

### Step 2 — Connect your PortaPack

- Connect H4M+ to your computer via USB-C (data cable, not charge-only)
- Power the device normally

### Step 3 — Flash

1. Open **[hackrf.app](https://hackrf.app)** in Chrome or Firefox
2. Click **Connect Device** and select your PortaPack
3. Click **Manage Firmware** → **Flash Custom Firmware**
4. Select the `portapack-mayhem_OCI.ppfw.tar` file you downloaded
5. Wait ~3 minutes for the flash to complete
6. Device reboots automatically

**TPMS TX** will appear in the **Transmit** menu.

---

## Using the App

1. Navigate to **Transmit → TPMS TX**
2. Select vehicle **Make**, **Model/Type**, and **Year**
   - The protocol info line updates automatically (e.g. `Schrader @ 315 MHz`)
3. Press **Edit** next to the ID field and enter the 8-digit hex sensor ID from the replacement part label
4. Set the target **PSI** and ambient **Temp (°C)**
5. Press **TX** — the device transmits the encoded packet
6. Drive 10+ mph or use an OBD tool to confirm ECU registration

---

## Vehicle Protocol Reference

| Make | Submodel | Year | Protocol |
|------|----------|------|----------|
| Toyota | Truck/SUV (Tundra/Tacoma/4Runner/Sequoia) | All | Schrader 315 MHz |
| Toyota | Car/CUV (Camry/Corolla/RAV4/Highlander) | < 2020 | Pacific 315 MHz |
| Toyota | Car/CUV (Camry/Corolla/RAV4/Highlander) | ≥ 2020 | Schrader 315 MHz |
| Ford | F-150 / F-250/F-350 / Transit | All | Schrader 315 MHz |
| Ford | Car/CUV (Fusion/Escape/Explorer/Edge) | < 2015 | Schrader 315 MHz |
| Ford | Car/CUV (Fusion/Escape/Explorer/Edge) | ≥ 2015 | Continental 433 MHz |
| Chevrolet / GM / Buick | Truck/SUV-HD (Silverado/Sierra/Suburban/Tahoe) | All | Schrader 315 MHz |
| Chevrolet / GM / Buick | Car/CUV (Malibu/Equinox/Traverse/Impala) | < 2016 | Schrader 315 MHz |
| Chevrolet / GM / Buick | Car/CUV (Malibu/Equinox/Traverse/Impala) | ≥ 2016 | Continental 433 MHz |
| Honda | All | < 2018 | Pacific 315 MHz |
| Honda | All | ≥ 2018 | Schrader 315 MHz |
| Chrysler | All | < 2012 | Schrader 315 MHz |
| Chrysler | All | ≥ 2012 | Continental 433 MHz |
| Subaru | All | All | Pacific 315 MHz |
| BMW | All | All | Continental 433 MHz |
| Mercedes | All | All | Continental 433 MHz |
| Nissan / Dodge / Jeep / Ram / Hyundai / Kia | All | All | Schrader 315 MHz |

---

## TX Gain

TX gain is controlled globally in **Settings → Radio → TX Gain** and applies to all transmit apps. Recommended setting is 47 dB for real-world range. Use 14 dB for bench testing close to the vehicle.

---

## Firmware Version

This release is built from **Mayhem nightly 2026-03-05** on the `next` branch.

> ⚠️ **Do not update Mayhem through hackrf.app after flashing this firmware.** Updating to a newer nightly will replace this build and remove the TPMS TX app. A new release will be posted here when an updated build is available.

---

## For Developers — Building from Source

If you want to build the firmware yourself or contribute improvements, see the full build guide in the repo:

1. Fork [portapack-mayhem/mayhem-firmware](https://github.com/portapack-mayhem/mayhem-firmware) and clone the `next` branch
2. Copy `ui_tpms_tx.cpp` and `ui_tpms_tx.hpp` from this repo into `firmware/application/apps/`
3. Add `apps/ui_tpms_tx.cpp` to `firmware/application/CMakeLists.txt`
4. Add include and app table entry to `firmware/application/ui_navigation.cpp`
5. Build with Docker:
```bash
docker run --rm --platform linux/amd64 -v $(pwd):/havoc portapack-dev \
  bash -c "cd /havoc && rm -rf build && mkdir build && cd build && cmake .. -G Ninja && ninja baseband && ninja"
```

See `TPMS_TX_Changes.docx` in the releases for the complete list of API changes required for the current Mayhem nightly.

---

## License

The TPMS TX application source code (`ui_tpms_tx.cpp`, `ui_tpms_tx.hpp`) is released under the **GPL-3.0** license, consistent with the Mayhem firmware project it is built upon.

The compiled firmware binary includes the full Mayhem firmware which is also GPL-3.0. See [portapack-mayhem/mayhem-firmware](https://github.com/portapack-mayhem/mayhem-firmware) for full license details.
