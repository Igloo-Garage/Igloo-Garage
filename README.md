# Hi, I'm Rex | from REXABYTE SOFTWARE INC. 🇨🇦 👋

> **"Engineering bare-metal mobile emulators (C++23 / Rust / ARM64 JIT / Vulkan & GLES) and native AI media systems (.NET 11 AOT + TensorRT). Zero frameskip, zero bloat."**

---

### 🛠️ Tech Stack & Expertise

| Category | Tools & Technologies |
| :--- | :--- |
| **Emulation & Graphics** | ![C++23](https://img.shields.io/badge/-C%2B%2B20%2F23-00599C?style=flat&logo=cplusplus&logoColor=white) ![Rust](https://img.shields.io/badge/-Rust-000000?style=flat&logo=rust&logoColor=white) ![Vulkan](https://img.shields.io/badge/-Vulkan-AC162C?style=flat&logo=vulkan&logoColor=white) ![OpenGL ES](https://img.shields.io/badge/-OpenGL_ES_3.2-5586A4?style=flat&logo=opengl&logoColor=white) ![ARM64 JIT](https://img.shields.io/badge/-ARM64_JIT-0091BD?style=flat&logo=arm&logoColor=white) ![Android NDK](https://img.shields.io/badge/-Android_NDK-3DDC84?style=flat&logo=android&logoColor=white) ![Kotlin](https://img.shields.io/badge/-Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white) |
| **AI & Core Dev** | ![C#](https://img.shields.io/badge/-C%23-239120?style=flat&logo=c-sharp&logoColor=white) ![.NET 11 AOT](https://img.shields.io/badge/-.NET_11_AOT-512BD4?style=flat&logo=.net&logoColor=white) ![NVIDIA TensorRT](https://img.shields.io/badge/-NVIDIA_TensorRT-76B900?style=flat&logo=nvidia&logoColor=white) ![ONNX Runtime](https://img.shields.io/badge/-ONNX_Runtime-005A9C?style=flat&logo=onnx&logoColor=white) ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![Deno](https://img.shields.io/badge/-Deno-000000?style=flat&logo=deno&logoColor=white) ![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat&logo=node.js&logoColor=white) ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white) |
| **Infrastructure** | ![AWS](https://img.shields.io/badge/-AWS-232F3E?style=flat&logo=amazon-aws&logoColor=white) ![Windows](https://img.shields.io/badge/-Windows-0078D6?style=flat&logo=windows&logoColor=white) ![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat&logo=linux&logoColor=black) ![TrueNAS](https://img.shields.io/badge/-TrueNAS-0095D5?style=flat&logo=truenas&logoColor=white) ![Networking](https://img.shields.io/badge/-Networking-333333?style=flat&logo=wireshark&logoColor=white) |
| **Automation** | ![PowerShell](https://img.shields.io/badge/-PowerShell-5391FE?style=flat&logo=powershell&logoColor=white) ![FFmpeg](https://img.shields.io/badge/-FFmpeg-007808?style=flat&logo=ffmpeg&logoColor=white) ![Batch](https://img.shields.io/badge/-Batch-4D4D4D?style=flat&logo=gnubash&logoColor=white) |
| **Retro Tech** | ![MacOS](https://img.shields.io/badge/-Classic_MacOS-000000?style=flat&logo=apple&logoColor=white) ![Hardware](https://img.shields.io/badge/-Retro_Hardware-E91E63?style=flat) |

---

## 🚀 Featured Projects
*(Portfolio & Systems R&D featured on [www.rexsprolab.com](https://www.rexsprolab.com/))*

### 🕹️ Arcade & Console Emulators
> Hardware-sympathetic, mobile-first emulators tuned for TBDR GPUs (Mali / Adreno), big.LITTLE core affinity, and thermal-throttled real-world SoCs—without relying on frameskipping.

- **Model 3-Vulkan** — Vulkan-powered Sega Model 3 arcade emulator featuring native MSAA, modern pipeline synchronization, and cross-platform performance.
- **M2EA** — Native Android Sega Model 2/2A/2B emulator with a custom ARM64 i960 JIT, Qualcomm GSR 1.0 upscaling, and single-pass Trinitron CRT shaders.
- **S2XEA** — Namco System 22 / Super System 22 Android emulator powered by a custom ARM64 68020 JIT and high-resolution rendering pipeline.
- **SaturnEA** — Multi-threaded Sega Saturn emulator for Android built with a custom SH-2 ARM64 hybrid JIT, high-res VDP1/VDP2 rasterization, and Vulkan post-processing.
- **ZNXEA** — Native Android port for PS1-derived arcade boards (Capcom ZN-1/2, Namco System 11/12, Taito FX-1/G-Net), engineered for locked 60 FPS even on aging, thermally constrained mobile hardware.

---

### ⚙️ Media, AI & Systems Engineering

#### 🤖 1. MediaRestorer AI | Enterprise Media Restoration Platform
> High-performance AI media restoration system engineered for automated artifact reduction, neural upscaling, and localized compute clustering.

- **Tech Stack:** PyTorch, Multi-GPU Acceleration, Distributed Inference, Media Pipelines
- **Localized GPU Compute:** Custom inference engine optimized for local multi-GPU acceleration clusters, delivering zero-latency enterprise media restoration without cloud reliance.
- **Automated Enhancement Pipeline:** End-to-end neural network processing pipeline designed for batch video/image upscaling, frame interpolation, and artifact removal.

#### 📺 2. YT-Smart-Assistant | High-Concurrency Media Pipeline
> Full-stack media archiving solution built for high-throughput stream extraction, sub-second demuxing, and cross-device remote IPC.

- **Tech Stack:** Deno Runtime, TypeScript, WebSockets, FFmpeg, Async Concurrency
- **Stream Synchronization:** Custom async pipeline performing real-time subtitle timestamp repair, dynamic stream re-mapping, and zero-loss multiplexing.
- **Concurrency Safeguards:** Robust state-machine and file-system locking architecture preventing "ghost file" race conditions under heavy parallel streams.
- **Remote IPC Signaling:** Low-latency WebSocket protocol enabling mobile edge devices to trigger and monitor server-side download jobs.

#### ⚡ 3. SacdForge | High-Performance .NET 11 Native Systems
> Zero-allocation desktop processing engine compiled with .NET 11 Native AOT for instantaneous startup and maximum execution throughput.

- **Tech Stack:** C#, .NET 11, Native AOT, Algorithmic Optimization
- **Zero-Allocation Boot:** Compiled via .NET 11 Native AOT for sub-10ms cold startup times and ultra-low RAM overhead.
- **High-Throughput Matching Engine:** Custom $O(1)$ string and binary pattern matching algorithms engineered for real-time structural parsing and media formatting.

#### 🖼️ 4. MyWall v2 | Cross-Platform Local Media Manager
> Next-generation desktop media manager and scrapers built on Tauri v2 and Rust for lightweight, native performance.

- **Tech Stack:** Tauri v2, Rust, TypeScript, Desktop Systems Architecture
- **Native Rust Core:** Multi-threaded asynchronous Rust backend ensuring high-speed local file indexing, metadata parsing, and cache management.
- **Resilient Scraper Engine:** High-performance async web scraper pipeline designed for structured media metadata extraction and dynamic organizing.

#### 🛡️ 5. ShadowLink | Protocol Reverse Engineering & Stream Engine
> Advanced stream-sniffing backend and browser extension designed for resilient protocol analysis and dynamic extraction.

- **Tech Stack:** Deno, TypeScript, Chrome Extension API (MV3), Network Protocol Analysis
- **Protocol Bypass Architecture:** Stream-sniffing backend built to dynamically inspect, extract, and bypass complex DRM protection, anti-bot Referer walls, and token-gated CDN endpoints.
- **Decoupled Architecture:** Asynchronous communication bridge connecting client-side browser extensions with Deno edge runtime environments.

---

### 💬 Connect with me
[![Website](https://img.shields.io/badge/Website-rexsprolab.com-111318?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.rexsprolab.com/)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub_Sponsors-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Igloo-Garage)
[![YouTube](https://img.shields.io/badge/YouTube-Visit_My_Channel-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@Igloo-Garage)
[![Bilibili](https://img.shields.io/badge/Bilibili-Visit_My_Channel-fb7299?style=for-the-badge&logo=bilibili&logoColor=white)](https://space.bilibili.com/447933613)

---
*“Infrastructure is not just about building the new; it’s about understanding the foundation of the old.”*
