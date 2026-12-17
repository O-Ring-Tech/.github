<div align="center">

# OpenRing

### An open, modular, and AI-ready wearable research platform

[Website](https://o-ring.tech) ·
[Contact](mailto:contact@o-ring.tech)

[![License: MIT](https://img.shields.io/badge/License-MIT-2ea44f.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-open%20wearable-1769aa.svg)](https://o-ring.tech)

<img src="hardware/Assets/Boards.png" alt="OpenRing daughter boards, main board, and debug board" width="100%">

</div>

## Open wearable infrastructure for research and prototyping

OpenRing is a research-grade wearable electronics platform for physiological sensing, embedded AI, multimodal data collection, and rapid hardware experimentation.

The platform combines a compact flexible main board, interchangeable daughter boards, low-power Zephyr-based firmware, Bluetooth connectivity, and software tools for acquiring and working with raw, time-synchronized sensor data. Researchers can reconfigure modalities such as PPG, motion, temperature, capacitive touch, haptics, and visual feedback without rebuilding the complete system.

OpenRing is intended to make wearable research more transparent, reproducible, and extensible—from the PCB and embedded software to mobile applications and analysis pipelines.

## What's in this repository

Everything needed to build, program, and use an OpenRing device lives in this one repository. Each folder is self-contained and has its own README.

| Folder | Contents |
| --- | --- |
| [`hardware/`](hardware) | Altium Designer sources, component libraries, schematics, PCB layouts, generated documentation, and manufacturing outputs for the flexible main board, the Haptic, PPG, Temperature, and Touch daughter boards, the sensor panel, and the debug board. |
| [`firmware/`](firmware) | Zephyr / nRF Connect SDK firmware for the nRF54L15 main board (board `OpenRing/nrf54l15/cpuapp`): board definition, sensor and actuator drivers, Bluetooth services, synchronized acquisition, and one optional daughter-board shield per build. |
| [`mobile-app/`](mobile-app) | Under Development |
| [`python-sdk/`](python-sdk) | Under Development |
| [`typescript-sdk/`](typescript-sdk) | Under Development |
| [`debugprobe/`](debugprobe) | Firmware for a Raspberry Pi Debug Probe or Pico, used as the SWD and UART programmer for OpenRing boards. |
| [`.github/profile/`](.github/profile) | Text and images for the ORING GitHub organization page. |

## Getting started

Clone the repository together with its one submodule (FreeRTOS, used by `debugprobe/`):

```bash
git clone --recurse-submodules https://github.com/Anda-Technology/oring.git
cd oring
```

If you already cloned without `--recurse-submodules`, run `git submodule update --init`.

**Firmware.** Install the nRF Connect SDK toolchain as described in [`firmware/SETUP.md`](firmware/SETUP.md), then build and flash the base image from the `firmware/` folder:

```bash
cd firmware
cmake --preset openring_nrf54l15_cpuapp_base
cmake --build --preset openring_nrf54l15_cpuapp_base
west flash -d build/app/base
```

Builds for each daughter board, tests, and build options are described in [`firmware/BUILD.md`](firmware/BUILD.md).


**Hardware.** Open `hardware/OpenRing_V1R1.DsnWrk` in Altium Designer. Manufacturing files for each board are under its `Output/` folder; see [`hardware/README.md`](hardware/README.md) for the layout.

## Contributing

ORING is an open-source project, and contributions are welcome across hardware, firmware, mobile development, SDKs, documentation, testing, sensor integration, power optimization, and embedded machine learning. Start by opening an issue in this repository to discuss a proposal, or submit a focused pull request with a clear description and validation notes.

By contributing improvements, examples, integrations, and experimental results, you help make open wearable research easier to reproduce and extend across laboratories and products.

## Partnerships and research collaboration

We welcome collaboration with universities, research groups, companies, and other organizations working in wearable computing, digital health, sensing, embedded intelligence, and related fields. For joint research, platform evaluation, teaching, integration, or partnership opportunities, contact [contact@o-ring.tech](mailto:contact@o-ring.tech).

Learn more about the platform at [o-ring.tech](https://o-ring.tech).

## License

ORING is released under the permissive [MIT License](LICENSE), enabling use, modification, distribution, and commercial development subject to the license terms. Each folder keeps its own `LICENSE` file with the copyright notice that applies to that part of the code; keep those notices when you copy or redistribute it.

## Research-use notice

ORING is a research and prototyping platform. It is not a medically certified device and must not be used for clinical diagnosis or treatment without the validation, approvals, and controls required for the intended use.
