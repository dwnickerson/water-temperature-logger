# Changelog

## 2026-11-29 — Gateway Rev 21 bench

- Per-packet SNR CSV column, SNR history, selected-packet decoding margin, and period SNR statistics.
- Storage utilization and recording-day estimates, warnings at 80%/90%, archive deletion, optional oldest-archive retention disabled by default, and protection during catch-up jobs.
- Preserves pre-SNR CSV backup and accepts earlier log schemas. Existing saved-upload plans require a fresh check after migration.
- Targets ESP32 4.0.0 and RadioLib 8.0.0. Dashboard and CSV tests and simulated retention passed; full board compilation and hardware validation pending.

## Current firmware

- **Gateway Rev 21:** Bench candidate; see the dated entry above.

- **Gateway Rev 20:** Local logging with optional SH1106 and invitation-only website reporting. Adds interrupted-write recovery and upload retries. The reporting gateway has been field-tested. Hardware testing without an OLED remains open.
- **Transmitter Rev 3:** Rediscovers a probe after an invalid reading, attempts radio sleep after initialization/configuration errors and retries boot-ID generation after an RNG timeout. The packet format and cadence match Rev 2. Build and simulated checks passed. Hardware testing remains open.

## 2026-11-12 — Gateway downloads synced and outdoor test started

- Imported the published November 11 Wi-Fi setup builds: display revision 9 and no-display revision 7. Both pause saved-network reconnects during setup and print hotspot diagnostics. No-display hardware validation is pending; the underlying cause of the hotspot issue remains unconfirmed.
- Recorded the first outdoor battery-only reading: 3.97 V at 5:29:34 AM CST from a 3,000 mAh battery, with no solar connected.

## 2026-11-06 — Manufacturer reply and follow-up clarified

- Added a dated summary of Seeed’s November 4 support reply, separating its bandwidth, power, antenna and host statements from unresolved documentation questions.
- Recorded the follow-up’s exact running +10 dBm/SF9 profile, report-page request, antenna/cable details and host-integration questions.
- Clarified that the reply did not confirm coverage for the current 500 kHz build and that a final RF-team answer is still pending.
- Documentation only; no radio settings or firmware changed.

## 2026-11-06 — Next experiment recorded

- Recorded remote store-and-forward logging as the next attempt after the current build’s validation, before automatic website reporting.
- Added the visit-and-collect exchange, onboard-flash sizing assumptions, safe acknowledgment/reclaim requirements, timekeeping questions and interruption/power-loss tests.
- Existing hardware is the first test candidate; no SD card, RTC or replacement board has been selected as a requirement.
- Planning/documentation only; no firmware behavior changed.

## 2026-11-06 — Dedicated repository foundation

- Added the project README, explicit transmitter/gateway terminology, wiring, Arduino setup and troubleshooting.
- Included both gateway variants in separate folders: no-display revision 6 and SH1106 display revision 8.
- Included the existing nRF52840 transmitter with flash sleep fix revision 2.
- Added data/storage documentation, verification checklist, status/roadmap, solar observations and unresolved radio review.
- Added MIT licensing for original code/documentation, separate branding terms, third-party notices, security policy and contribution guidance.
- Firmware imported without functional changes. This entry is not a newly tested field release.

## 2026-11-05 — Gateway display revision 8

- Added the supplied centered logo without accompanying text and centered OLED text layouts.
- Added continuous probe / time-weather / dashboard / logo cycling; removed the one-minute display timeout.
- Retained short USER display toggle and five-second hold for Wi-Fi setup.
- Added optional queued background weather lookup using the saved city/state or ZIP, with NTP/local clock handling and stale/unavailable indications.
- Kept CSV schema, local storage, deployment history, Wi-Fi settings, SD-disabled state and cloud-off behavior.
- Compiled for XIAO_ESP32S3 on ESP32 core 3.3.2 with RadioLib 7.1.2, U8g2 2.36.17 and ArduinoJson 7.4.2: **1,282,831 bytes program (38%)**, **51,120 bytes static RAM (15%)**. Runtime TLS/task allocation is additional.
- Live API checks returned Tupelo, MS / 38801 and weather/time-offset data. Full hardware/field validation remains open.

## 2026-11-03 — Seeed baseline download set

- No-display XIAO ESP32S3 gateway revision 6 with local logging, Wi-Fi setup, deployment metadata, graphs and radio diagnostics.
- nRF52840 transmitter with factory-derived ID, 15-minute cadence, sensor-quality reporting and flash sleep fix revision 2 (source dated November 2).
- Bench reception/logging and home Wi-Fi reconnection reported working. These imports have not been freshly compiled in the November 6 documentation session.
