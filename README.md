# Agraw Mindaye

Embedded firmware engineer at Stukes Defense (bare-metal ARM Cortex-M, register-level peripheral drivers, and secure onboard data acquisition) and contract access-control specialist at United Nations Headquarters.

I studied Computer Science at NJIT and work directly at the hardware-software boundary—writing C/C++ drivers against reference manuals, tracing bus traffic on logic analyzers and oscilloscopes, and building deterministic state machines validated across multi-hour stress tests. Alongside embedded systems, I am building bare-metal Linux, Proxmox virtualization, and x86 hardware triage skills through a full workstation teardown and home lab documented below.

**[agrawmin.com](https://agrawmin.com)** · **[LinkedIn](https://linkedin.com)**

**Core Stack:** `C` · `C++` · `Python` · `Bash` · `ARM Cortex-M` · `STM32` · `ESP32` · `I2C / SPI / UART / USB CDC` · `FatFs` · `Linux` · `Proxmox VE` · `TCP/IP` · `Logic Analyzer / Oscilloscope`

### Projects

**Secure Data Acquisition Platform** — Firmware engineer at Stukes Defense. Bare-metal STM32U575 (ARM Cortex-M33) platform featuring clock/watchdog bring-up, register-level I2C sensor drivers (LSM6DSOX, TMP117), a raw SPI microSD block driver over FatFs, and Heatshrink-compressed, AES-256-GCM encrypted block logging. *Source private.*

**Bare-Metal Proxmox & Linux Home Lab** — Full hardware teardown and rebuild of an AM5 x86 workstation (Ryzen 9 7900X, ASUS B650E, 64 GB DDR5) into a bare-metal Proxmox VE Linux host. Covers BIOS/UEFI configuration, thermal baselining, storage cutover guardrails, local networking, Python/Bash health-check scripts (`smartctl`, `ethtool`, `dmesg`), and ops-style Markdown runbooks. → [`bare-metal-proxmox`](https://github.com)

**Smart Environment Dashboard** — ESP32 environmental monitor with SD card logging, an I2C LCD, and button navigation using non-blocking polling logic so background sensor sampling never stalls during UI review. → [`Smart-Environment-Dashboard`](https://github.com)

**LED Control Panel** — Button-driven hardware state machine on Arduino featuring input debouncing and modular separation between hardware I/O and application logic.

### Experience

* **Embedded Firmware Engineer** — Stukes Defense (Early-Stage Startup), Lyndhurst, NJ · Dec 2025 – Present
* **Security Access Specialist (Contract)** — United Nations Headquarters, Dept. of Safety and Security, New York, NY · May 2026 – Present
* **AI Trainer (Contract)** — Handshake AI, Remote · Oct 2025 – Mar 2026
* **Software Developer Intern** — NAGY Ventures, Newark, NJ · Sep 2024 – Dec 2024
