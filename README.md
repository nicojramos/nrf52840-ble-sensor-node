# nRF52840 BLE Sensor Node

A compact four-layer Bluetooth LE sensor node for wearables and smart-agriculture probes. It uses the bare **nRF52840** SoC (aQFN-73) with a **2.4 GHz PCB trace antenna**, an **MPU-6050** 6-axis IMU and a **BME280** temperature / humidity / pressure sensor. It runs from a single LiPo cell and charges over **USB-C**. Designed from schematic to fabrication files in **KiCad 9**.

![3D render of the board](docs/img/board-3d.webp)

**Status:** design complete, fabrication files released. The prototype has not been built yet.

| | |
|---|---|
| Board | 25.8 × 35.2 mm, 4 layers, FR-4 1.6 mm |
| Parts | 48 parts (single-sided assembly, all parts on top) |
| Radio | nRF52840: Bluetooth 5 LE (2 Mbps, Coded PHY long range), Thread / Zigbee capable; TI SWRA117D inverted-F PCB antenna |
| Sensors | MPU-6050 accelerometer + gyroscope, BME280 environmental sensor (shared I²C bus) |
| Power | 1S LiPo on a JST PH connector, MCP73831 charger (≈210 mA) from USB-C, AP2112K 3.3 V LDO |
| DRC | 0 errors, 0 unrouted, schematic parity OK. 2 warnings: the USB-C outline overhangs the board edge by design. |

## Features

- **Bare-chip nRF52840:** the design follows Nordic's reference circuit. It has the 32 MHz crystal (Y1, 12 pF load capacitors), the 32.768 kHz crystal for the low-power RTC (Y2), the DC/DC inductors (10 µH + 15 nH) and decoupling on every DEC pin.
- **RF path:** an L-match (3.9 nH series, 1 pF shunt) and a 100 pF DC block sit between the ANT pin and the TI SWRA117D antenna, so the antenna can be tuned on the first prototype. The antenna's shorting stub goes to the ground plane through its via.
- **Sensors:** the MPU-6050 (address 0x68) and BME280 (address 0x76) share one I²C bus with 4.7 kΩ pull-ups.
- **Charging:** an MCP73831 charges the cell from USB VBUS and drives a charge-status LED. USB-C has 5.1 kΩ CC pull-downs for 5 V from any USB-C charger.
- **USB device:** the nRF52840's USB PHY is wired to USB-C through 27 Ω series resistors, for firmware updates (DFU) or a USB CDC console.
- **Debug:** a 10-pin 1.27 mm Cortex debug header (SWD + reset) and a reset button.

## Signal map

| nRF52840 pin | Net | Function |
|---|---|---|
| P0.26 | I2C_SDA | IMU + environmental sensor data |
| P0.27 | I2C_SCL | IMU + environmental sensor clock |
| P0.18 / nRESET | nRESET | Reset button and debug header |
| SWDIO / SWDCLK | SWD | Programming and debug |
| D+ / D− | USB | USB 2.0 full speed |
| P0.00 / P0.01 | XL1 / XL2 | 32.768 kHz crystal |

## Board views

| Top | Bottom |
|---|---|
| ![Top side](docs/img/board-top.webp) | ![Bottom side](docs/img/board-bottom.webp) |

## Design decisions

### Stack-up and RF
- Four layers: signals + RF on top / solid GND / 3.3 V plane / signals.
- A rule area under the antenna keeps every layer free of copper, as TI's SWRA117D application note requires. The ground plane starts right at the antenna feed.
- The RF trace from the ANT pin through the matching network is short and direct, over the solid ground plane.

### Power
- In normal-voltage mode, VDD and VDDH are tied together to 3.3 V and DCCH is left open. The 10 µH + 15 nH inductor pair on DCC lets firmware enable the internal DC/DC regulator, which cuts the radio's current draw compared to the internal LDO.
- The VDD pins are decoupled with 100 nF and 4.7 µF capacitors placed close to the package.

### Layout
- The nRF52840 aQFN-73 (0.5 mm pitch) is fanned out with 0.127 mm traces.
- Wide traces neck down to pad width before they enter fine-pitch pads, so the solder-mask openings stay the size of the pads.
- Silkscreen text is 0.8 mm minimum. Reference designators that don't fit are on the assembly drawing.

## Notes for the next revision

- The AP2112K's 55 µA quiescent current dominates the sleep budget. A nano-power LDO such as the TPS7A02 (25 nA) would bring sleep current into the single-digit µA range.
- The MPU-6050 is not recommended for new designs. An ICM-42670-P or LSM6DSO would cut IMU current and allow wake-on-motion. The INT pin should also go to a GPIO.
- Use a LiPo cell with a built-in protection circuit. The board has no separate cell protection.

## Repository layout

```
hardware/          KiCad 9 project (schematic, PCB) + schematic PDF
fabrication/
  Nodo_Sensor_IoT_gerbers.zip    Upload this to the PCB manufacturer
  gerbers/                       Gerber X2 + Excellon drill files (unzipped)
  assembly/                      BOM, pick-and-place, assembly drawing
docs/              Case study page (served with GitHub Pages), renders, schematic and copper-layer images
```

## License

© 2026 Nicolas Ramos. All rights reserved. This repository is published as a design portfolio. Contact me if you want to reuse the design.
