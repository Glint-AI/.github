<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/glint-banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/glint-banner-light.svg" />
    <img src="../assets/glint-banner-dark.svg" alt="Glint — AI Research & Engineering" width="100%" />
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-AI%20Research%20%26%20Engineering-0f172a?style=flat-square&labelColor=1e293b" alt="Focus" />
  <img src="https://img.shields.io/badge/Domains-AI%20Models%20%7C%20Neural%20Graphics%20%7C%20Real--Time%20AI-0f172a?style=flat-square&labelColor=1e293b" alt="Domains" />
  <img src="https://img.shields.io/badge/Targets-Mobile%20%7C%20Handheld%20%7C%20PC-0f172a?style=flat-square&labelColor=1e293b" alt="Targets" />
  <img src="https://img.shields.io/badge/Releases-CC%20BY--NC--ND%204.0-10b981?style=flat-square&labelColor=1e293b" alt="License" />
</p>

<p align="center">
  <a href="https://github.com/Glint-AI/glint-sr-nano"><strong>Glint SR Nano</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/Glint-AI/glint-sr-nano/releases">Releases</a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/Glint-AI/glint-sr-nano/blob/main/docs/BENCHMARKS.md">Benchmarks</a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/Glint-AI/glint-sr-nano/issues/new?template=commercial_licensing.yml">Commercial Licensing</a>
  &nbsp;&middot;&nbsp;
  <a href="https://ko-fi.com/glintai">Support on Ko-fi</a>
</p>

---

**Glint** is an AI research and engineering organization building efficient, real-time AI models and inference technologies—spanning neural graphics (super-resolution, frame generation, video synthesis), computer vision, and next-generation on-device AI.

Our model families scale cleanly across hardware tiers—starting with [**`glint-sr-nano`**](https://github.com/Glint-AI/glint-sr-nano) (phones, tablets, handhelds, and low-power edge devices)—all engineered to run locally with zero cloud dependency.

## Research & Technology Ecosystem

| Project | Tier / Target | Overview | Status |
| :--- | :--- | :--- | :---: |
| [**`glint-sr-nano`**](https://github.com/Glint-AI/glint-sr-nano) | Mobile & Low-Power Spatial SR | Real-time `1.5×–4×` AI super-resolution in standard ONNX (`1.66–4.47 ms` @ 1080p on mobile NPU) for phones, tablets, handhelds, and edge devices | **v4.4.0** |
| **`glint-sr-small`** | Handhelds & Low-Power PCs | Lightweight spatial super-resolution tuned for gaming handhelds, integrated graphics (iGPUs), and low-wattage laptops | *Planned* |
| **`glint-sr-medium`** | Mid-Range PCs | Balanced quality-and-performance super-resolution for mainstream desktop and laptop GPUs without dedicated AI hardware | *Planned* |
| **`glint-sr-large`** | Mid-Range PCs (Tensor) | High-detail super-resolution leveraging Tensor/AI cores for faster inference on mid-range RTX and AI-capable GPUs | *Planned* |
| **`glint-sr-xlarge`** | High-End PCs (Tensor) | Maximum-fidelity real-time super-resolution designed for flagship desktop GPUs with dedicated Tensor/AI acceleration | *Planned* |
| **`glint-vsr`** | Temporal / Video SR | Next-generation multi-frame temporal video super-resolution research | *Research* |

## Core Focus

- **Scalable Model Families** — Purpose-built tiers from ultra-lightweight mobile/edge (`glint-sr-nano`) to high-fidelity PC/desktop (`glint-sr-xlarge`), without sacrificing real-time responsiveness.
- **High-Fidelity Quantization** — Low-precision inference engineered to preserve fine visual detail and perceptual sharpness.
- **Cross-Silicon Portability** — Standard ONNX model delivery that adapts cleanly across mobile NPUs, Apple Silicon, desktop GPUs, and embedded accelerators.
- **Real-Hardware Verification** — Every release is evaluated on physical hardware alongside unseen game and video benchmarks.

## Licensing & Partnerships

Public Glint model packs are available free for **personal, academic, research, and non-commercial use** under **CC BY-NC-ND 4.0** through official GitHub Releases.

Planning to use Glint in a commercial product, app, or paid service? **Please reach out and ask first** — commercial use requires permission, so just submit a quick [Commercial Licensing Inquiry](https://github.com/Glint-AI/glint-sr-nano/issues/new?template=commercial_licensing.yml) on GitHub (also for OEM/ISV integration, custom silicon targets, or research partnerships).

## Support Research & Training Compute

Training AI models takes serious GPU compute — especially now that GPUs and electricity cost more than ever :(.

If Glint's models are useful to you, voluntary one-time tips help fund GPU training runs and R&D for upcoming models *(no perks or commercial rights attached)*:

[![Sponsor Glint on GitHub](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-0f172a?style=flat-square&logo=githubsponsors&logoColor=ea4aaa&labelColor=1e293b)](https://github.com/sponsors/Glint-AI)
[![Support Glint on Ko-fi](https://img.shields.io/badge/Support%20Glint-Ko--fi-0f172a?style=flat-square&logo=ko-fi&logoColor=ffffff&labelColor=1e293b)](https://ko-fi.com/glintai)
