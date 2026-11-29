# delta-bdi-enclosure

A 3D-printable enclosure for an ESP32 bridge running [delta_bdi](https://github.com/aminorjourney/esphome-delta-bdi), the ESPHome component for Delta's BDI-series inverters (as used in the Ford Home Integration System).

![The enclosure, open, with the XIAO ESP32-S3 inside](images/assembled.jpg)

## What it fits

It's designed for a Seeed Studio XIAO ESP32-S3. A small heatsink on the chip is optional, but I'd suggest it if the box lives outside. The board's U.FL antenna connector goes to an SMA bulkhead connector in the case wall through a U.FL-to-SMA pigtail, so you can fit a proper 2.4 GHz antenna outside. The inverter's Bluetooth is weak, so the external antenna matters.

## Parts

| File | Print in |
|---|---|
| `models/enclosure-body.3mf` | Tough plastic (see Printing) |
| `models/enclosure-lid.3mf` | Tough plastic |
| `models/tpu-gasket.3mf` | TPU |
| `models/tpu-cable-grommet.3mf` | TPU |
| `models/tpu-antenna-washer.3mf` | TPU |

## Printing

If the box will live outside, print the body and lid in ASA-CF or another hard-wearing, outdoor-rated material. Indoors, the material matters less. The gasket, cable grommet and antenna washer are TPU, so the box seals.

## Hardware

- 4 × M3 heat-set inserts
- 4 × M3 screws for the lid (I used 16 mm)
- Seeed Studio XIAO ESP32-S3
- A small heatsink for the chip (optional; suggested outside)
- U.FL to SMA female bulkhead pigtail
- 2.4 GHz SMA antenna
- USB-C cable and a power source that survives a power cut (see the delta_bdi README)

## Photos

![Closed, with the antenna fitted and the mounting tab on top](images/closed-side.jpg)

![The lid, screwed down](images/closed-lid.jpg)

![The TPU grommet sealing the USB cable entry](images/cable-grommet.jpg)

![The TPU gasket seated in the lid](images/lid-gasket.jpg)

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): you can share and adapt it, including commercially, as long as you credit me. See [LICENSE](LICENSE).
