# EXP-01: Wired Headset `AudioFlinger` & `AudioPolicy` Audit

* **Date:** 2026-11-03 (published 2026-12-24)
* **Status:** `Verified` (Wired Route Only — USB Route Remains `OPEN`)
* **Device / Route:** Infinix X6832 (Stock Android 13, API 33) — 3.5 mm Wired Headset (`AUDIO_DEVICE_OUT_WIRED_HEADSET`)
* **Target App:** Apple Music (`com.apple.android.music` v7.0.0, `versionCode 1614`, `targetSdk 36`, UID `10471`)

---

## 1. Hypothesis / Angle

Determine what sample rate and PCM format Apple Music actually submits to `AudioTrack`, and verify whether Android's `AudioFlinger` routes active playback through a fixed-rate system mixer on a stock, unrooted device.

---

## 2. Method

Captured five paired `dumpsys media.audio_flinger` and `dumpsys media.audio_policy` snapshots during **active** Apple Music playback (not paused or in standby) across 44.1 kHz, 48 kHz, and 96 kHz tracks.

Each dump was decoded from its original UTF-16 output and verified directly by matching:
* Target UID (`10471`) and PID (`8436`)
* Active audio session (`47121`)
* Active `AudioFlinger` track row against its paired `AudioPolicy` port ID, stream flags, and submitted format

---

## 3. Observed Telemetry

### Active Output Thread (Identical Across All 5 Runs)

```text
Output thread:  AudioOut_15 type 0 (MIXER)
I/O handle:     21
Standby:        no
Sample rate:    48000 Hz
HAL format:     0x3 (AUDIO_FORMAT_PCM_32_BIT)
Channel mask:   0x3 (Stereo)
HAL frames:     2048 | HAL buffer: 16384 bytes
Output devices: 0x4 (AUDIO_DEVICE_OUT_WIRED_HEADSET)
Flags:          0x8 (AUDIO_OUTPUT_FLAG_DEEP_BUFFER)
```

*Full sanitized verbatim excerpts across all 5 runs are included in:*
* [`audioflinger-excerpts.txt`](./audioflinger-excerpts.txt)
* [`audiopolicy-excerpts.txt`](./audiopolicy-excerpts.txt)

### Active Apple Music Track & Paired Policy Matrix

| Run | Track ID | Active Port | Client Rate | Client Format | Mixer Rate | HAL Format |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- |
| 1 | `4612` | `6999` | `44,100 Hz` | `PCM16` (`0x1`) | `48,000 Hz` | `PCM32` (`0x3`) |
| 2 | `4618` | `7007` | `44,100 Hz` | `PCM_FLOAT` (`0x5`) | `48,000 Hz` | `PCM32` (`0x3`) |
| 3 | `4622` | `7011` | `44,100 Hz` | `PCM_FLOAT` (`0x5`) | `48,000 Hz` | `PCM32` (`0x3`) |
| 4 | `4613` | `7000` | `48,000 Hz` | `PCM_FLOAT` (`0x5`) | `48,000 Hz` | `PCM32` (`0x3`) |
| 5 | `4609` | `6996` | `96,000 Hz` | `PCM_FLOAT` (`0x5`) | `48,000 Hz` | `PCM32` (`0x3`) |

*All five paired `AudioPolicy` dumps corroborate `uid=10471`, `allowPlaybackCapture=true`, `AUDIO_USAGE_MEDIA`, flags `0xa00`, deep-buffer flags `0x8`, and identical active port IDs and submitted formats.*

---

## 4. Verdict & Caveats

* **OBSERVED:**
  * Apple Music submitted native track rates (`44,100 Hz`, `48,000 Hz`, and `96,000 Hz`) to `AudioTrack`.
  * All five active tracks terminated on `AudioOut_15`, a `48,000 Hz` / `PCM32` `MIXER` thread bound to `AUDIO_DEVICE_OUT_WIRED_HEADSET`.
  * `0 Effect Chains` were listed on the active thread section.
* **INFERRED:**
  * `44.1 kHz` and `96 kHz` client streams cannot pass through a `48 kHz` mixer without sample-rate conversion along this wired route.
  * The `48 kHz` track matches the mixer rate, but passing through a `MIXER` thread may still involve mixing, gain scaling, or format conversion (`PCM_FLOAT` -> `PCM32`).
  * A 32-bit HAL mixer container (`PCM32`) does **not** prove 32 bits of source precision, and `0 Effect Chains` on this thread does not rule out processing elsewhere in the stack.
* **OPEN / Caveats (Do Not Overgeneralize):**
  * **Wired != USB:** These five dumps only measure the **3.5 mm wired headset route**—they do **not** establish behavior on the AUDIOCULAR D07 USB DAC route (scheduled for `exp-05`).
  * **Missing 192 kHz track:** No `192 kHz` Apple Music active track row was captured in this batch.
  * **Unresolved format switch:** On `44.1 kHz` runs, the submitted format varied between `PCM16` (`0x1`) and `PCM_FLOAT` (`0x5`) even on a repeated 24/44.1 track; the trigger remains open.
