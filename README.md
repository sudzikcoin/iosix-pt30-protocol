# IOSiX ELD Raw Data — Reverse Engineering

> **⚠️ CORRECTION (2026-12-29)**
>
> Earlier versions of this README were wrong on two points:
>
> 1. **f17 is not the fuel rate — it is HDOP** (GPS horizontal dilution of precision, 0.1 resolution;
>    `99.9` = degraded-fix sentinel). **f7 is not fuel either — it is engine hours since engine start**
>    (0.05 h quantum). This stream carries **no fuel measurement** at all.
> 2. **The device is an IOSiX ELD, not a "PT30".** IOSiX and Pacific Track are different
>    manufacturers: the PT30 is a Pacific Track product with its own, different protocol. The `pt30_`
>    prefix of the data file names below is historical and kept so existing links do not break.
>
> The field table and the sections below are corrected. The earlier write-up linked under Credits
> repeats the old claims.

Raw data captured from an IOSiX ELD (BLE J1939/OBD-II) dongle
installed in a 2024 Freightliner Cascadia (Detroit DD15 engine).

The device streams data over BLE in a CSV-like format starting
with `Data: 1,` (engine running) or `Data: 0,` (engine off).
This repo contains both raw BLE fragments and reassembled CSV
lines for protocol analysis.

## Field Mapping (corrected 2026-12-29)

| Field | Index | J1939 SPN | Units | Range | Description |
|-------|-------|-----------|-------|-------|-------------|
| f1  | 0  | — | string | — | VIN |
| f2  | 1  | SPN 190 | RPM | 409–1726 | Engine RPM (99999 = no signal) |
| f3  | 2  | — | km/h | 0–114 | GPS speed |
| f4  | 3  | SPN 245 | miles | ~563000 | Lifetime odometer |
| f5  | 4  | SPN 244 | miles | 0–389 | Trip distance (resets per session) |
| f6  | 5  | SPN 247 | hours | 9011–9026 | Lifetime engine hours |
| **f7**  | 6  | — | **hours** | 0–4.45 | **Engine hours since engine start** (0.05 h quantum) — NOT fuel |
| f8  | 7  | SPN 168 | volts | 12.47–14.13 | Battery voltage |
| f9  | 8  | — | MM/DD/YY | — | Date string |
| f10 | 9  | — | HH:MM:SS UTC | — | Time string |
| f11 | 10 | — | degrees | decimal | GPS latitude |
| f12 | 11 | — | degrees | decimal | GPS longitude |
| f13 | 12 | SPN 84  | km/h | 0–119 | Wheel speed (capped at 119) |
| f14 | 13 | — | degrees | 0–358 | Compass heading |
| f15 | 14 | SPN 523 | gear# | 0–10 | Current gear (0 = neutral) |
| f16 | 15 | — | m | -159–1200 | GPS altitude |
| **f17** | 16 | — | **—** | 0–39.8 | **HDOP** (0.1 resolution; 99.9 = degraded-fix sentinel) — NOT fuel rate |
| f18 | 17 | — | seconds | 1398–48000 | Session counter (~1/sec, monotonic) |
| f19 | 18 | — | constant | 349 | Packet type flag (always 349 for `Data: 1`) |

## Fuel: not in this stream

No field of this stream carries fuel. An earlier version of this README claimed f17 was the
instantaneous fuel rate (L/h × 0.1) and f7 a cumulative fuel counter, based on a correlation with
gear at highway speed. Both claims were wrong: f17 is HDOP and f7 is engine hours since engine start
(see the table). Fuel use for an IOSiX-equipped truck can only be estimated (for example from a
road-load model and the odometer/engine-hour counters), not read from this stream.

## f16

f16 is the GPS altitude in metres (negative values are possible near or below sea level and on a
poor fix). It goes empty together with the rest of the GPS block (f11–f17) when the fix is lost.

## Credits

Decoded by [SuVerse](https://suverse.io) team during operational
deployment in Felix Transport fleet. Detailed write-up:
["How we reverse-engineered the IOSiX protocol"](https://suverse.io/news/iosix-pt30-protocol-reverse-engineering) (written before the correction above; it repeats the f17-is-fuel claim).

## Investigation context

Our mobile app initially read field
**f7** and labelled it as `fuelRateGph`. On a Detroit DD15 in a
loaded semi-truck, this produced physically impossible readings
— around 3.4 gal/h at idle (real range 0.5–0.9 gal/h) and 2.4
gal/h at 65 mph cruise (real range 3.5–5 gal/h). Investigating
which field actually carries instantaneous fuel rate (SAE J1939
PGN 65266 / SPN 183) was the goal that produced this dataset.

The answer is that this stream has no fuel field: f7 is engine hours since
engine start and f17 is HDOP. The earlier "f17 = fuel rate" conclusion came from a
spurious correlation with gear and is withdrawn (see the correction at the top).

## BLE protocol notes

- Each BLE notification packet: 20 bytes total
- Byte 0: sequence counter (0–255 wrap)
- Bytes 1–19: ASCII payload (CSV chunk)
- Median fragment payload: 18–19 bytes
- 85% of fragments are exactly 19 bytes
- One CSV line spans approximately 8 BLE fragments
- CSV records are terminated with `\r\n`
- Occasional `Buffer: 0,N,N,0` lines appear between data records

The mobile app (Expo/React Native, `react-native-ble-plx`)
currently uses a `parseCycle` function expecting a 7-line cycle
(`PACKET_CYCLE_SIZE = 7`), but the device emits single-line CSV
per record. The app accidentally works for RPM because BLE
fragmentation aligns with field boundaries by coincidence — but
this is fragile.

## Files

| File | Description |
|------|-------------|
| `pt30_raw_ble_fragments_active.jsonl` | raw BLE log, active session (1.6 MB) |
| `pt30_raw_ble_fragments_prior_session_2024.jsonl` | prior session (757 KB) |
| `pt30_raw_ble_fragments_prior_session_2023.jsonl` | older session (226 KB) |
| `pt30_decoded_csv_lines.txt` | all 5665 reassembled CSV lines |
| `pt30_fragments_annotated.txt` | first 5000 BLE fragments with seq/len/payload |
| **`pt30_samples_by_mode.txt`** | **most useful** — CSV samples grouped by engine mode (idle, cruise, coast, high_load) with all 19 fields labeled |
| `decode_ble.py` | reassemble CSV from raw BLE fragments |
| `decode_samples.py` | group samples by engine mode |
| `README.txt` | original plaintext README with support-question list |

Each JSON line in the `*.jsonl` files has the shape:

```json
{"timestamp":<unix_ms>,"raw":"<base64 of 20 bytes>"}
```

The first byte of the decoded 20-byte payload is the sequence
counter; the remaining 19 bytes are ASCII characters of the CSV
stream.

## Statistics

- Total BLE fragments captured: **41,836**
- Total decoded CSV lines: **5,665**
- `Data: 1,` (engine running) records: **4,941**
- `Data: 0,` (engine off) records: **~724**

## Hardware

- **Truck:** 2024 Freightliner Cascadia
- **Engine:** Detroit Diesel DD15 (~12.8L displacement)
- **VIN:** `1XXXXXXXXXXXXXXXX`
- **Dongle:** IOSiX ELD (BLE-equipped J1939/OBD-II reader). Not a Pacific Track PT30 — that is a
  different manufacturer's device with a different protocol.

## Reproducing the decode

```bash
python3 decode_ble.py       # reassembles all three jsonl files
python3 decode_samples.py   # groups by engine mode
```

Both scripts expect the jsonl files in the same directory.

## Disclaimer

This repository documents protocol observations made through normal
operational use of legally purchased IOSiX hardware in our
fleet. No firmware was decompiled, no protected technical measures
were circumvented. Published in good faith under interoperability
provisions (DMCA §1201(f), EU Software Directive Article 6) for
the purpose of correctly integrating IOSiX devices into our fleet
management system.

If IOSiX believes this publication infringes their rights, please
contact info@suverse.io and we will work with you to find an
appropriate resolution.

## License

Data published for protocol reverse engineering. No commercial
restrictions. The VIN field has been redacted (`1XXXXXXXXXXXXXXXX`)
to depersonalize the dataset; GPS coordinates are preserved as-is
because they are essential for sample-by-sample interpretation.
The trip path is I-40 westbound from Rockwood, TN toward
Walthill, NE.

## Contributions welcome

If you recognize the PT30 protocol or have the IOSiX ROM-stream
BLE CSV spec, please open an issue or PR mapping any of the
unknown fields (f7, f13, f14, f16, f17, f18) to J1939 SPN numbers.
