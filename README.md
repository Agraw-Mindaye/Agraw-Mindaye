# Agraw Mindaye

Firmware engineer at Stukes Defense (bare-metal ARM Cortex-M, sensor driver
bring-up, and secure onboard data acquisition).

I studied CS at NJIT and spent most of it well above the hardware. Embedded systems pulled me down the stack and most of my work now is
drivers written against reference manuals, protocol traffic traced on a logic
analyzer, and state machines that have to hold up unattended. Alongside firmware, I'm moving
into data center and hardware technician work: servers, power, cooling, and
methodical break-fix. For now that's a home lab, documented below.

**[agrawmin.com](https://www.agrawmin.com)** · [LinkedIn](https://www.linkedin.com/in/agraw-min/)

---

`Embedded C/C++` · `Ladder Logic / Structured Text` · `ARM Cortex-M` · `STM32` ·
`ESP32` · `I2C / SPI / UART` · `FatFs` · `Logic analyzer / oscilloscope`

---

### Projects

**Secure Data Acquisition Platform** — Bare-metal Cortex-M33 platform for a
defense sensor application. Board bring-up, register-level I2C drivers, an SPI
microSD driver written from scratch, and authenticated encryption at rest.
Sole firmware developer. *Source not public.*
→ [Case study](https://www.agrawmin.com/projects/data-acquisition-platform)

**[Bare-Metal Proxmox Bring-Up](https://github.com/Agraw-Mindaye/bare-metal-proxmox)** — Home lab: tearing down,
cleaning and rebuilding an AM5 desktop (Ryzen 9 7900X, ASUS B650E) into a Proxmox VE host.
Documented like a change ticket: verified backups, a captured BIOS baseline and a
Windows thermal baseline taken before any hardware is touched, with after-rebuild
temperatures to compare against. *In progress: Phase 0 of 6 complete.*

**[Smart Environment Dashboard](https://github.com/Agraw-Mindaye/Smart-Environment-Dashboard)** — ESP32 environmental monitor with
SD logging and an I2C LCD. Non-blocking scheduling so background sampling never
stalls while the user scrolls the log.
→ [Case study](https://www.agrawmin.com/projects/smart-environment-dashboard)

**[LED Control Panel](https://github.com/Agraw-Mindaye/LED-Control-Panel)** — Button-driven mode state machine with
interrupt-based input handling and debounce.
→ [Case study](https://www.agrawmin.com/projects/led-control-panel)

### Experience

**Software Development Intern** — NAGY Ventures, Newark NJ · Sep–Dec 2024
Built a centralized client portal in React, integrating real-time social media
APIs for engagement tracking and cutting manual reporting overhead.
