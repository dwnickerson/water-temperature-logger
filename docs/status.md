# Project status

[Back to README](../README.md)

## What I have running

The field setup uses a Seeed XIAO nRF52840 transmitter and a XIAO ESP32S3 gateway, each with its matching Wio-SX1262 carrier. The transmitter reads one DS18B20 and sends about every 15 minutes. The gateway saves reports internally and serves a local dashboard over Wi-Fi.

The gateway is a custom LoRa-to-Wi-Fi gateway, not a LoRaWAN gateway. The `receiver` filenames are retained to avoid disrupting Arduino sketch names.

## November 29, 2026 — Receiver reliability and storage

The two receivers are being compared against the same field transmitter. After the November 24 software update on receiver 108 and later placement changes, the reference receiver logged all 96 reports over the displayed November 28 day. Receiver 109 has experienced intermittent misses. The Seeed 110061501 antenna is under comparison; historical SNR is needed to evaluate signal quality alongside RSSI and packet delivery.

Revision 21 is a bench candidate for the existing ESP32S3 gateway. It records SNR per packet and adds archive management, free-space estimates, warnings, and opt-in retention. Browser/CSV tests and simulated retention checks passed. Full target compile, migration on hardware, persistence, retention and online catch-up checks remain pending. The field-tested Rev 20 is the baseline.

## Evidence and limits

| Area | Evidence available | Still to establish |
|---|---|---|
| Probe and radio | User-confirmed DS18B20 readings and successful gateway saves | Calibration and representative installed-range performance |
| Gateway baseline | Wi-Fi setup, reconnection after power loss, dashboard and CSV confirmed during bench use | Long-duration retention/outage/low-storage tests on the deployed build |
| Transmitter identity | Factory-derived 16-character ID appears in reports | Fleet provisioning/ownership workflow |
| External flash sleep | Tested board reported JEDEC `0x856015`; sleep command sent and QSPI released | Actual battery-only idle current and runtime |
| Gateway Rev 20 | Field gateway uploaded a single missing reading with probe depth and resumed online reporting after Wi-Fi returned | No-display hardware validation and longer-duration retention, outage and storage testing |
| Transmitter Rev 3 | Build and simulated probe reconnect, radio error and RNG timeout checks passed | Bench and field validation on hardware |
| Weather | Live API checks resolved Tupelo, MS and ZIP 38801 and returned weather/time offset | Device TLS/heap/offline behavior; appropriate service arrangement for rollout |
| Solar experiment | New light’s battery rose from 3.87 V at 12:38 to 3.96 V at 14:16 on November 5 after sunlight exposure | Charging current, energy balance with transmitter attached, cloudy-day performance and seasonal runtime |
| Radio authorization | Seeed confirmed the 907.8 MHz fixed-channel profile falls within the Wio-SX1262 DTS module grant | Verify the installed antenna assembly, enclosure labeling and finished-host emissions |
| Private online reporting | Production pairing and catch-up exercised on a field gateway | Longer-term reliability and measurement review for model use |

The solar voltage change is consistent with charging, but it is not a measurement of mAh added or proof of sustainable operation. USB-powered voltage reports are not battery-discharge tests.

See the [radio status](radio-status.md) for Seeed’s November 16 clarification and the remaining integration checks.

## Outdoor battery-only test

The initial battery-only reading was recorded November 12, 2026, with a fully charged 3,000 mAh battery and no USB or solar connected. Node `75511ECEDAE223A0` reported **3.97 V at 5:29:34 AM CST**, its first reading under battery power. The Tupelo weather app showed **52°F air temperature at 5:31 AM**; that is nearby weather context, not a measurement at the battery. For the current run, the transmitter has been on its 3,000 mAh battery since November 13. On November 18, after about five days, it was still reporting about 3.98 V. The trial is ongoing.

## Next steps in order

1. Verify the installed antenna assembly, enclosure label and host integration for the reference build. See [radio status](radio-status.md).
2. Validate Rev 21 compilation, CSV migration, SNR persistence, retention and catch-up on the spare receiver; compare matched sequences and antennas against Rev 20, then extend no-display checks.
3. Calibrate/check the probe against an appropriate reference and keep bench/air data clearly marked.
4. Track battery voltage and elapsed time until recharge before comparing battery-only and solar operation.
5. Test weather protection, installation, range, restarts, router outages and storage limits.
6. **Next experiment after the current validation: remote store-and-forward.** Log on the transmitter’s onboard flash with no permanent gateway; collect missing records during a site visit using verified batches and safe acknowledgments. Start with existing hardware and test timekeeping, power loss, interrupted downloads and confirmed-record reclaim. See the [experiment plan](store-and-forward.md). This is not implemented yet.
7. Extend the private production pilot and review the quality of shared field measurements before considering them for model validation.
8. Consider model use only after measurement quality, metadata, continuity and validation support it.

There is no measured “runs forever” solar result, guaranteed field battery life, finished national fleet management, or completed FCC compliance claim.

## Firmware provenance

- Display revision 9 and no-display revision 7: copied from the November 11 project-site downloads. Both pause saved-network reconnects during setup and report Wi-Fi state over serial. The cause of the invisible hotspot remains unconfirmed. The previous sketches remain in Git history.

- Display gateway revision 8: the exact sketch delivered in `Bluegill-receiver-revision-8-SH1106.zip` on November 5, 2026; no functional changes made for this repository import.
- No-display gateway revision 6: imported from the previous project download dated November 3, 2026. Original Git blob: `c85ac014cb597523d591538e07ed9520f67e1663`.
- Transmitter Rev 3: built November 16, 2026. Retains the Rev 2 reporting interval, packet format and external flash sleep handling.
- Transmitter flash sleep fix revision 2: imported from that same download set. Original Git blob: `f60c907d039d2ebf17db9b884beae6233e155252`.

The previous journal/downloads were hosted with [The Southern Bluegill project page](https://thesouthernbluegill.com/observations/projects/water-temperature-logger/). This dedicated repository now groups the current Seeed firmware and documentation.
