# Android Lossless Audio Routing Lab

> **Status:** `Active Research (In Progress)`  
> **Core Question:** Does Apple Music Hi-Res Lossless actually reach an external USB DAC at its native sample rate and integrity on a stock Android phone—or are we just paying for a badge?

This repository is an ongoing, evidence-driven engineering lab notebook investigating Android's audio pipeline (`AudioTrack` -> `AudioPolicy` -> `AudioFlinger` -> `HAL` / USB Audio Class 2.0) on a stock, non-rooted device. Findings, diagnostic prototypes, negative results, and new routing approaches are published incrementally as each milestone is audited and verified.

> **Scope Note:** This is a technical research and diagnostics repository—**not** a finished bit-perfect audio player. It does not involve rooting, modifying Apple Music, or bypassing DRM.

---

## Test Environment

| Component | Details |
| :--- | :--- |
| **Phone** | Infinix Hot 30 5G (`Infinix X6832`, MediaTek MT6833G) |
| **OS** | Stock Android 13 (API 33), unrooted, locked bootloader |
| **USB DAC** | AUDIOCULAR D07 (USB-C, USB Audio Class 2.0) |
| **Target Source** | Apple Music (`com.apple.android.music` v7.0.0) |
| **Tooling** | Kotlin (Android Studio / Gradle), Wireless ADB, `dumpsys`, USB descriptor inspection |

## Non-Negotiable Constraints

* **Stock device only:** No root, bootloader unlock, custom ROM, or system partition edits.
* **Security intact:** Banking apps, Play Integrity, and DRM compatibility remain untouched.
* **Legitimate source:** Apple Music performs its own decoding; no DRM circumvention or app patching.
* **Platform-legal APIs:** Diagnostic prototypes use ordinary user-consented Android APIs only.

---

## Pipeline Under Investigation

> **Disclaimer:** This flowchart represents the *expected* audio pipeline under investigation and is **not final**—it will be updated as research continues and new empirical findings emerge.

```text
┌────────────────────────────┐
│        Apple Music         │   Source app (com.apple.android.music, UID 10471)
└────────────────────────────┘
              │
              ▼
┌────────────────────────────┐
│         AudioTrack         │ ◄── [1] Submitted track rate & format? (44.1/48/96 kHz OBSERVED)
└────────────────────────────┘
              │
              ▼
┌────────────────────────────┐
│   AudioFlinger & Policy    │ ◄── [2] Fixed 48 kHz mixer? (OBSERVED on wired; OPEN on USB)
└────────────────────────────┘
              │
              ▼
┌────────────────────────────┐
│      HAL & Kernel USB      │ ◄── [3] Native direct USB path or UAC2 clock? (OPEN)
└────────────────────────────┘
              │
              ▼
┌────────────────────────────┐
│       AUDIOCULAR D07       │   External USB Audio Class 2.0 DAC
└────────────────────────────┘
```

---

## Investigation Log & Queue

Experiments are logged append-only under `experiments/` as each audit is sanitized and published.

| ID | Milestone | Core Question | Current Verdict | Status |
| :--- | :--- | :--- | :--- | :--- |
| [`exp-01`](experiments/exp-01-wired-audioflinger/README.md) | Wired `AudioFlinger` & `AudioPolicy` Audit | Does Apple Music bypass Android's 48 kHz mixer on wired output? | 44.1, 48 & 96 kHz tracks all hit a `48 kHz` / `PCM32` `MIXER` (`AudioOut_15`). Resampling required on wired route; **USB route still unmeasured**. | `Verified` |
| `exp-02` | UID-Filtered `AudioPlaybackCapture` | Can a stock app capture Apple Music PCM via public APIs, and from what stage? | — | `Queued` |
| `exp-03` | D07 UAC2 Descriptors & Clock Probe | Can we map the DAC topology and query its live sample rate read-only? | — | `Queued` |
| `exp-04` | 192 kHz Float32 Synthetic Tone Sweep | Does Android's capture path pass ultrasonic frequencies (10–40 kHz)? | — | `Queued` |
| `exp-05` | Active USB DAC Route via Wireless ADB | Does Apple Music trigger a native direct/format-preserving USB path? | — | `In Progress` |

---

## Evidence Standards

Every claim published in this lab uses strict verification labels:

* **`OBSERVED`** — Directly supported by raw logs, USB descriptors, or inspected signal telemetry.
* **`REPORTED`** — Stated by an app UI (e.g., player fidelity badges) without independent hardware verification.
* **`INFERRED`** — Engineering interpretation drawn from observed data.
* **`OPEN`** — Not yet established experimentally.
