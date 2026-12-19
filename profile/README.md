<p align="center">
  <a href="https://opendeaf.ai">
    <img src="https://opendeaf.ai/brand/opendeaf-logo-1024.png" width="96" height="96" alt="OpenDeaf" style="border-radius: 22px;" />
  </a>
</p>

<h1 align="center">OpenDeaf</h1>

<p align="center">
  <strong>Open-weights 3D sign language foundation models.</strong><br/>
  Cantonese &amp; 60 languages to continuous 55-bone 3D Hong Kong Sign Language (HKSL) — running 100% offline on iPhone in 588 MB and scaling to a 35B-A3B flagship.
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

### OpenDeaf1 Model Family (`Apache-2.0` · Native Safetensors)

| Model | Role | Specs | License | Weights |
| :--- | :--- | :--- | :--- | :--- |
| **`OpenDeaf1-0.8B`** | Airplane-Mode All-in-One Edge | 588 MB · Apple MLX 4-bit + CoreML Motion · ~85 ms offline | Apache-2.0 | [Hugging Face](https://huggingface.co/OpenDeaf/OpenDeaf1-0.8B) |
| **`OpenDeaf1-4B`** | Real-Time Live Bridge Planner | 4.0B · `extra833` F1 `0.7906` · 0 false assertions on `held107` | Apache-2.0 | [Hugging Face](https://huggingface.co/OpenDeaf/OpenDeaf1-4B) |
| **`OpenDeaf1-35B-A3B-Pro`** | Flagship MoE Document & Civic Engine | 3B active / 35B MoE · `360/360` Cant. status · `0.8059` F1 | Apache-2.0 | [Hugging Face](https://huggingface.co/OpenDeaf/OpenDeaf1-35B-A3B-Pro) |
| **`OpenDeaf1-Motion-32M-Fast`** | 4-Step Shortcut CFM DiT 3D Motion | 31.6M params · `17.25 ms` Apple Silicon / `36.5 ms` GPU · `0.0 mm` pen | Apache-2.0 code\* | [Hugging Face](https://huggingface.co/OpenDeaf/OpenDeaf1-Motion-32M-Fast) |
| **`OpenDeaf1-VAE-10M`** | 6-Group 3D Kinematic Motion Codec | 9.7M params · 55-Bone `rot6d` + ARKit-52 · `6.17 ms` decode | Apache-2.0 code\* | [Hugging Face](https://huggingface.co/OpenDeaf/OpenDeaf1-VAE-10M) |

<sub>\* Zero SMPL-X / MANO / non-commercial rig lock-in (`opensign.vrm55.v1`, commercial-safe VRM/MHR). See our [Data &amp; Ethics Charter](https://opendeaf.ai/charter/) for complete upstream dataset provenance.</sub>

### Principles

1. **Free & Offline Forever for Individuals:** Everyday sign language accessibility should work on the MTR with zero internet and zero paywalls.
2. **Privacy by Architecture:** Hospitals, schools, courts, and newsrooms can run OpenDeaf air-gapped on-premise — never sending citizen records to an opaque cloud.
3. **Built *With* the Deaf Community:** Every automated benchmark carries `"human_or_deaf_validation": false` until native Hong Kong Deaf signers and certified HKSL interpreters evaluate and co-design the system. Never a substitute for qualified human interpreters in medical, legal, or emergency settings.

> Are you a Hong Kong Deaf signer, certified HKSL interpreter, Deaf NGO, accessibility researcher, or engineer? Try our [caption-hidden blind evaluation](https://opendeaf.ai/eval/) and tell us honestly what is still broken.
