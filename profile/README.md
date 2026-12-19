<p align="center">
  <a href="https://opendeaf.ai">
    <img src="https://opendeaf.ai/brand/opendeaf-logo-1024.png" width="96" height="96" alt="OpenDeaf" style="border-radius: 22px;" />
  </a>
</p>

<h1 align="center">OpenDeaf</h1>

<p align="center">
  <strong>The World's First Open-Weights Foundation Model Family for 3D Sign Language.</strong><br/>
  OpenDeaf1 is built to scale to every sign language on Earth.<br/>
  Hong Kong Sign Language (HKSL) is our flagship release and first benchmark.
</p>

<p align="center">
  <a href="https://opendeaf.ai"><strong>Website &amp; 3D Demos</strong></a> ·
  <a href="https://github.com/OpenDeaf/opendeaf"><strong>Source Code (Apache-2.0)</strong></a> ·
  <a href="https://huggingface.co/OpenDeaf"><strong>Hugging Face Models</strong></a> ·
  <a href="https://opendeaf.ai/charter/"><strong>Data &amp; Ethics Charter</strong></a> ·
  <a href="https://opendeaf.ai/eval/"><strong>Deaf Blind Eval</strong></a> ·
  <a href="https://outsmartchad.com/writing/2026-12-19-opendeaf1-two-tier-sign-language/"><strong>Technical Report</strong></a>
</p>

---

OpenDeaf is a frontier AI lab for 3D sign language. We share a semantic backbone across **60+ input languages** and a 3D motion engine across the model family. The engine represents 55 bone rotations in `rot6d` and facial movement with ARKit-52. Extending OpenDeaf1 to ASL, CSL, BSL, JSL, LSF, Auslan and beyond requires language-specific grammar, vocabulary and evaluation by Deaf signers.

### Offline Edge for everyday conversations

[**OpenDeaf1-0.8B Edge**](https://huggingface.co/OpenDeaf/OpenDeaf1-0.8B) runs **100% offline** on iPhone and Apple Silicon Macs, even in airplane mode. One **588 MB** package combines a 4-bit MLX planner with CoreML 3D motion at **~85 ms** end to end. Everyday conversations stay on your device. No cloud, telemetry or subscription. Free forever for personal use.

### 3D Sign Translation API for developers and institutions

Use the [hosted cloud API](https://opendeaf.ai/api/) for high-throughput apps and broadcasts, or run an [air-gapped workstation](https://opendeaf.ai/enterprise/) inside an enterprise, hospital or public agency.

- **OpenDeaf1-4B** streams 3D signing into developer apps and live broadcasts.
- **OpenDeaf1-35B-A3B Pro** processes complex official PDFs with deterministic parsing and V1–V6 safety checks. Parsing took **20.6 ms** on a four-page government document.

Pro scored **360/360** on Cantonese grammatical status, **356/360** across 60 input languages and **0.8059 F1** on directed events.

> **Research preview** · `"human_or_deaf_validation": false`
>
> These are automated benchmarks. Use qualified interpreters in medical, legal, financial and emergency settings. [Help evaluate HKSL clips without captions →](https://opendeaf.ai/eval/)

---

### OpenDeaf1 model family

| Model | Role | Specs | License | Weights |
| :--- | :--- | :--- | :--- | :--- |
| **`OpenDeaf1-0.8B`** | Offline Edge | 588 MB · Apple MLX 4-bit + CoreML Motion · ~85 ms offline | Apache-2.0 | [Hugging Face](https://huggingface.co/OpenDeaf/OpenDeaf1-0.8B) |
| **`OpenDeaf1-4B`** | Streaming API planner | 4.0B · `extra833` F1 `0.7906` · 0 false assertions on `held107` | Apache-2.0 | [Hugging Face](https://huggingface.co/OpenDeaf/OpenDeaf1-4B) |
| **`OpenDeaf1-35B-A3B-Pro`** | Document API planner | 3B active / 35B MoE · `360/360` Cant. status · `0.8059` F1 | Apache-2.0 | [Hugging Face](https://huggingface.co/OpenDeaf/OpenDeaf1-35B-A3B-Pro) |
| **`OpenDeaf1-Motion-32M-Fast`** | 4-Step Shortcut CFM DiT 3D Motion | 31.6M params · `17.25 ms` Apple Silicon / `36.5 ms` GPU · `0.0 mm` pen | Research preview | [Hugging Face](https://huggingface.co/OpenDeaf/OpenDeaf1-Motion-32M-Fast) |
| **`OpenDeaf1-VAE-10M`** | 6-Group 3D Kinematic Motion Codec | 9.7M params · 55-Bone `rot6d` + ARKit-52 · `6.17 ms` decode | Research preview | [Hugging Face](https://huggingface.co/OpenDeaf/OpenDeaf1-VAE-10M) |

<sub>Source code is Apache-2.0. The v1 motion weights are a research preview with upstream dataset restrictions, including SignVerse-2M (CC BY-NC 4.0). See the [Data & Ethics Charter](https://opendeaf.ai/charter/) and individual model cards.</sub>

### Work with us

We welcome Deaf signers, interpreters, linguists and engineers. [Explore the source](https://github.com/OpenDeaf/opendeaf) or [join the HKSL blind evaluation](https://opendeaf.ai/eval/).
