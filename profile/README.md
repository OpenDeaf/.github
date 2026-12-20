<p align="center">
  <a href="https://opendeaf.ai">
    <img src="https://opendeaf.ai/brand/opendeaf-logo-1024.png" width="96" height="96" alt="OpenDeaf" style="border-radius: 22px;" />
  </a>
</p>

<h1 align="center">OpenDeaf</h1>

<p align="center">
  <strong>Open-weights foundation models for real-time 3D sign language generation from text, speech, and documents.</strong><br/>
  Starting deeply with Hong Kong Sign Language (HKSL). Built to scale across sign languages.
</p>

<p align="center">
  <a href="https://opendeaf.ai"><strong>Website &amp; Demos</strong></a> ·
  <a href="https://github.com/OpenDeaf/opendeaf"><strong>Source Code</strong></a> ·
  <a href="https://huggingface.co/OpenDeaf"><strong>Model Weights</strong></a> ·
  <a href="https://opendeaf.ai/charter/"><strong>Data Charter</strong></a> ·
  <a href="https://opendeaf.ai/eval/"><strong>Blind Eval</strong></a> ·
  <a href="https://outsmartchad.com/writing/2026-12-19-opendeaf1-two-tier-sign-language/"><strong>Technical Report</strong></a>
</p>

---

More than 70 million Deaf people worldwide use over 300 distinct sign languages, yet sign language remains largely absent from modern AI. OpenDeaf is an open-weights research and engineering effort focused on one thing: real-time 3D sign language generation — translating text, speech, and complex documents into anatomically clear, continuous 3D signing.

Our architecture separates language understanding (**60+ input languages**) from a shared 3D kinematic motion engine (**55 continuous 3D joint rotations (`rot6d`)** and **ARKit-52 facial controls**). We are starting with **Hong Kong Sign Language (HKSL)** — an underserved, grammar-rich language paired with spoken Cantonese — because doing one sign language honestly is how we earn the right to scale with Deaf communities to ASL, CSL, BSL, JSL, LSF, Auslan, and beyond.

### Two ways to run OpenDeaf1

- **Offline Edge (`OpenDeaf1-0.8B`)** — A single **588 MB** package running **100% offline** on iPhone and Apple Silicon Macs (~85 ms end-to-end, even in airplane mode). No cloud, no telemetry, free for everyday personal use.
- **3D Translation Engine & API (`OpenDeaf1-4B` / `35B-A3B-Pro`)** — Streaming 3D signing and structured official-document translation (PDF / DOCX / HTML with deterministic parsing and 6-point deterministic verification) for apps, broadcasts, hospitals, and public agencies, via [cloud API](https://opendeaf.ai/api/) or [on-premise servers](https://opendeaf.ai/enterprise/).

> **Early research preview** · `"human_or_deaf_validation": false`
>
> All reported figures are automated engineering benchmarks. Never rely on machine translation alone in medical, legal, financial, or emergency settings. Native HKSL signers and interpreters are warmly invited to review clips without captions at [opendeaf.ai/eval](https://opendeaf.ai/eval/).

---

### OpenDeaf1 Model Family

| Model | Role | Highlights | License | Weights |
| :--- | :--- | :--- | :--- | :--- |
| **`OpenDeaf1-0.8B`** | Offline Edge | 588 MB · Apple MLX 4-bit + CoreML Motion · ~85 ms offline | Apache-2.0 | [Hugging Face](https://huggingface.co/OpenDeaf/OpenDeaf1-0.8B) |
| **`OpenDeaf1-4B`** | Streaming planner | 4.0B · Event & polarity F1 `0.7906` (`extra833`) · 0 false assertions (`held107`) | Apache-2.0 | [Hugging Face](https://huggingface.co/OpenDeaf/OpenDeaf1-4B) |
| **`OpenDeaf1-35B-A3B-Pro`** | Document planner | 3B active / 35B MoE · `360/360` Cantonese polarity · `0.8059` event F1 | Apache-2.0 | [Hugging Face](https://huggingface.co/OpenDeaf/OpenDeaf1-35B-A3B-Pro) |
| **`OpenDeaf1-Motion-32M-Fast`** | 4-step CFM 3D motion | 31.6M · `17.25 ms` Apple Silicon / `36.5 ms` GPU · `0.0 mm` pen | Research preview | [Hugging Face](https://huggingface.co/OpenDeaf/OpenDeaf1-Motion-32M-Fast) |
| **`OpenDeaf1-VAE-10M`** | Part-factorized 3D Motion VAE | 9.7M · 55-bone `rot6d` + ARKit-52 · `6.17 ms` decode | Research preview | [Hugging Face](https://huggingface.co/OpenDeaf/OpenDeaf1-VAE-10M) |

<sub>Code is Apache-2.0. The v1 motion weights are a research preview with upstream dataset restrictions (including SignVerse-2M, CC BY-NC 4.0). Built with gratitude on top of Qwen, HKSL linguistic research (including Felix Sze 2022), open 3D motion datasets, Apple MLX/CoreML, and VRM standards. See our [Data & Ethics Charter](https://opendeaf.ai/charter/).</sub>
