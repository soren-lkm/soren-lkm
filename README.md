### Hi, I'm soren-lkm

Android system security / ROM porting enthusiast and developer. I work on **LSPosed modules, Android ROM ports, kernel builds, recovery device trees, and mobile tooling** — mostly around RedMagic 11 Air (NX799J, SM8750) and ColorOS.

---

### Focus Areas

| Area | What I do |
| --- | --- |
| Android ROM / Kernel | ColorOS porting for NX799J, GKI `android15-6.6` builds, AnyKernel3 packaging, vendor module / kABI compatibility |
| KernelSU ecosystem | FinaSU kernel integration, NoMount, manager certificate alignment |
| Xposed / LSPosed | WeChat enhancement modules, message tooling, environment detection experiments |
| Recovery | TWRP device tree bring-up for Nubia / RedMagic devices |
| Apps & Tools | Kotlin/Java Android apps, Python/C++ small services, offline data tools |

---

### Projects

- **[GKI_FinaSU](https://github.com/soren-lkm/GKI_FinaSU)** — Fork of the automated GKI kernel build workflow. NX799J / ColorOS port build: ACK `android15-6.6.143`, **FinaSU + NoMount**, no SUSFS/KPM, OnePlus 15 (PLK110) version string compatibility. See [NX799J/README.md](https://github.com/soren-lkm/GKI_FinaSU/blob/dev/NX799J/README.md).
- **[read-receipt-tracker](https://github.com/soren-lkm/read-receipt-tracker)** — Lightweight message read-receipt tracking service (Python + C++ implementations) for WeKit / WAuxiliary / WuYu / HChat modules; supports Termux, Linux, Docker and Render private deployment.
- **[twrp_device_nubia_nx799j](https://github.com/soren-lkm/twrp_device_nubia_nx799j)** — TWRP 16 device tree for RedMagic 11 Air (NX799J, sun / SM8750).
- **[redmagic_11_combo](https://github.com/soren-lkm/redmagic_11_combo)** — KernelSU / Magisk tuning module for RedMagic 11 series: drawer-style WebUI, five themes, temperature-based automatic fan control.
- **[dream-compose](https://github.com/soren-lkm/dream-compose)** — Android environment-detection app (v1.2.10), reverse-analysis / detection experiments.
- **[mora-magic-module](https://github.com/soren-lkm/mora-magic-module)** — LSPosed enhancement module for 魔姬助手: menu injection, message rewriting, custom snippets, file attachments, leveled logging.
- **[FanYue](https://github.com/soren-lkm/FanYue)** — 番阅: a 番茄小说 reader for Android (UI inspired by 轻小说文库 2.0), Kotlin.
- **[TomatoLib](https://github.com/soren-lkm/TomatoLib)** — 番茄书库: reads 番茄免费小说 offline cache, decrypts content and exports it; Android tool built without Gradle scripts (Apache-2.0).

---

### Tech Stack

| Area | Technologies |
| --- | --- |
| Android | Kotlin, Java, Xposed / LSPosed API, KernelSU, Magisk, TWRP |
| Kernel / ROM | Linux kernel config, GKI, Bazel / Kleaf, AnyKernel3, ColorOS porting |
| Backend | Python (Flask), C++ (native HTTP), SQLite |
| DevOps | GitHub Actions, Docker, systemd, Termux, Shell |
| Other | HTML / JavaScript, Git |

---

### Current Work

- RedMagic 11 Air (NX799J) ColorOS 17 port: system integration, boot / kernel compatibility and recovery support.
- Reproducible GKI kernel builds with FinaSU + NoMount and clean read-only boot analysis.

> Open to collaboration and issue reports on Android tooling, kernel builds and LSPosed modules.
