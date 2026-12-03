<div align="center">

# 13.3inch DSI LCD

**1920 × 1080 IPS display · 10-point capacitive touch · DSI interface**

**English** | [简体中文](README_ZH.md)

[Product](https://www.waveshare.com/13.3inch-dsi-lcd.htm) · [Wiki](https://www.waveshare.com/wiki/13.3inch_DSI_LCD) · [Mechanical Drawings](hardware/mechanical/) · [3D Model](hardware/mechanical/13.3inch-DSI-LCD.stp)

<img src="docs/images/13.3inch-DSI-LCD.png" alt="Waveshare 13.3inch DSI LCD" width="780">

</div>

## Overview

The Waveshare 13.3inch DSI LCD is a Full HD IPS display with 10-point capacitive touch for Raspberry Pi. It uses DSI for video and I²C for touch, with software-adjustable backlight brightness and a toughened-glass cover.

This repository provides mechanical drawings and a 3D model for enclosure design, mounting layout, and product integration. For wiring, operating system configuration, and display settings, see the [official Wiki](https://www.waveshare.com/wiki/13.3inch_DSI_LCD).

## Features

| Item | Specification |
| --- | --- |
| Display | 13.3-inch IPS |
| Resolution | 1920 × 1080 pixels |
| Touch | 10-point capacitive touch |
| Interfaces | DSI display · I²C touch |
| Brightness | Software-adjustable backlight |
| Cover | Toughened glass, 6H hardness |
| Compatible boards | Raspberry Pi 5 / 4B / 3B+ / 3A+ / 3B; CM5 / CM4 / CM3+ / CM3 with a suitable carrier board |
| Operating system | Raspberry Pi OS; see the Wiki for supported releases and setup |

## Resources

| Resource | File | Use |
| --- | --- | --- |
| Dimension drawing | [PDF](hardware/mechanical/13.3inch-DSI-LCD.pdf) | View dimensions, mounting holes, and front / side / rear views |
| 2D CAD drawing | [DWG](hardware/mechanical/13.3inch-DSI-LCD.dwg) | Import into CAD software for mounting and enclosure design |
| 3D CAD model | [STEP / STP](hardware/mechanical/13.3inch-DSI-LCD.stp) | Check assembly fit and enclosure clearance |
| Product details | [Official product page](https://www.waveshare.com/13.3inch-dsi-lcd.htm) | Specifications, accessories, and available options |
| User guide | [Official Wiki](https://www.waveshare.com/wiki/13.3inch_DSI_LCD) | Connections, software setup, and troubleshooting |

### Using the drawings

1. Open the PDF to review the overall dimensions and mounting positions.
2. Download the DWG or STEP file using GitHub's **Download raw file** button, then open it in compatible CAD software.
3. Check the drawing against the actual product revision and selected backplate option before finalizing your enclosure.

## Repository Structure

```text
13.3inch-DSI-LCD/
├── README.md
├── README_ZH.md
├── docs/
│   └── images/                  # Product image
└── hardware/
    └── mechanical/
        ├── README.md
        ├── README_ZH.md
        ├── 13.3inch-DSI-LCD.pdf  # Dimension drawing
        ├── 13.3inch-DSI-LCD.dwg  # 2D CAD drawing
        └── 13.3inch-DSI-LCD.stp  # 3D CAD model
```

## Support

For installation and configuration, start with the [official Wiki](https://www.waveshare.com/wiki/13.3inch_DSI_LCD). To report missing or incorrect repository files, please [open an issue](https://github.com/waveshareteam/13.3inch-DSI-LCD/issues) and include the product revision and affected filename.
