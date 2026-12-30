---
title: "Reverse-Engineering the IOSiX ELD BLE Protocol: What the Fields Really Are"
subtitle: "A field-by-field teardown of 5,665 CSV records from a 2024 Freightliner Cascadia's ELD dongle — including the two fields we got wrong the first time."
author: Dmitrii Sudzerovskii
tags: [j1939, telematics, reverse-engineering, fleet-management, iot, trucking]
canonical_url: https://labs.suverse.io/news/iosix-pt30-protocol-reverse-engineering
---

> **Correction (2026-12-30).** An earlier version of this text was wrong on four points:
> (1) **f17 is not the fuel rate — it is HDOP**, the horizontal dilution of precision of the GPS fix
> (0.1 resolution; 99.9 = degraded-fix sentinel); (2) **f7 is not fuel either — it is engine hours since
> engine start** (0.05 h steps); (3) **this IOSiX stream carries no fuel measurement at all**, so any CO2
> built on "f17 fuel" was not a measurement; (4) **the device is an IOSiX ELD, not a "PT30"** — the PT30 is a
> different device made by a different company, Pacific Track, with its own protocol. The text below is corrected.

## The problem

For months our PingPoint dashboard reported "fuel rates" that came from a mislabelled field. Idle: 3.4 gal/h. Highway cruise: 2.4 gal/h. Numbers existed, charts rendered, weekly reports went out. The values were the right order of magnitude, just inverted relative to physics.

The truck is a 2024 Freightliner Cascadia with a Detroit DD15. Idle on a DD15 is 0.5–0.9 gal/h. Cruise at 65 mph in a loaded semi is 3.5–5 gal/h. Climbing a grade is 6–8 gal/h. Our numbers were backwards because our own app was reading the wrong field.

## Why reverse-engineering was necessary

We had no CSV-over-BLE protocol document for this IOSiX device. We had two options: trust the label in our app, or capture the raw stream and figure it out ourselves.

We hooked the BLE characteristic on the driver phone via `react-native-ble-plx`, logged every notification packet to JSON Lines, and let the truck run. Across three driving sessions we captured **41,836 BLE fragments** (20 bytes each, first byte a sequence counter, 19 bytes ASCII) which reassembled into **5,665 complete CSV records**. Of those, 4,941 are `Data: 1,` records (engine running).

## Protocol structure

Each `Data: 1,` record is a flat CSV line of 19 fields. Example:

```
Data: 1,VIN,1163,97,563322.875,240.790,9026.20,2.75,14.07,
04/24/26,22:51:25,36.532367,-87.229690,100,313,6,926,1.3,22164,349
```

| Field | J1939 SPN | Units | Notes |
|---|---|---|---|
| f1 | — | string | VIN |
| f2 | 190 | RPM | Engine RPM (99999 = no signal) |
| f3 | — | km/h | GPS speed |
| f4 | 245 | miles | Lifetime odometer |
| f5 | 244 | miles | Trip distance (resets per session) |
| f6 | 247 | hours | Lifetime engine hours |
| **f7** | — | **hours** | **Engine hours since engine start** (0.05 h quantum) — NOT fuel |
| f8 | 168 | volts | Battery voltage |
| f9 | — | MM/DD/YY | Date |
| f10 | — | HH:MM:SS UTC | Time |
| f11 | — | degrees | GPS latitude |
| f12 | — | degrees | GPS longitude |
| f13 | 84 | km/h | Wheel speed (capped at 119) |
| f14 | — | degrees | Compass heading |
| f15 | 523 | gear# | Current gear (0 = neutral) |
| f16 | — | m | GPS altitude |
| **f17** | — | **—** | **HDOP** (0.1 resolution; 99.9 = degraded-fix sentinel) — NOT fuel rate |
| f18 | — | seconds | Session counter (~1/sec) |
| f19 | — | constant | Always 349 for `Data: 1` |

## The f7 trap

Our app read f7 as `fuelRateGph`. Three properties made the bug subtle.

First, **f7 has only 39 unique values across the entire 5,665-sample dataset**. It's a quantized counter, not a continuous measurement. Every increment is exactly 0.05.

Second, **the update cadence is irregular**: median 180 seconds, long stretches of no change followed by steps.

Third, deriving a rate as Δf7 / Δt produces values anywhere from 0 to over 300 "gal/h" depending on the sampling window.

We first concluded that f7 was a cumulative trip-fuel counter. That was also wrong: **f7 is engine hours since engine start** — 0.05 h is three minutes, it grows only while the engine runs and starts again from zero after the engine is switched off.

## f17: a second mistake

We grouped the dataset by engine state and looked for any field whose value tracked engine load. During sustained highway cruise, f17 appeared to rise in lower gears, and we read it as fuel rate in L/h × 0.1.

That conclusion was wrong. **f17 is HDOP** — the horizontal dilution of precision of the GPS fix — at 0.1 resolution, with 99.9 meaning a degraded or missing fix. It belongs to the GPS block of the record (f11–f17) and goes empty together with latitude, longitude, heading and altitude when the fix is lost. The apparent link to gear came from where and when the truck happened to drive, not from the engine. A correlation is not a decoding.

## What this means for AgentOS and PingPoint

**This IOSiX stream has no fuel field.** Per-load CO2 for IOSiX-equipped trucks is therefore always an **estimate**: either the EPA miles formula (loaded miles at 7 mpg plus empty miles at 8.75 mpg, times 10.18 kg of CO2 per gallon of diesel) or a road-load model over the odometer and engine-hour counters. A figure is called measured only when it comes from an engine fuel counter (J1939 SPN 250, total fuel used) — which this stream does not carry. Devices that do report fuel parameters, such as the Pacific Track PT30, use a different protocol and need their own decoder.

## Open data, open community

The full dataset, decoded CSV samples, and the Python decoder we used to reassemble fragments are on GitHub at [sudzikcoin/iosix-pt30-protocol](https://github.com/sudzikcoin/iosix-pt30-protocol) (the `pt30_` file-name prefix there is historical). VIN is redacted. Corrections are welcome as issues or pull requests.

## Closing

We trusted a field label and shipped wrong numbers for months — and then, while fixing it, trusted a correlation and got a second field wrong. The lesson worth carrying: check every primary data source against an independent reference — the GPS fix quality, the engine's own J1939 parameter, a fuel receipt — before anyone reads a number built on it.

— Dmitrii Sudzerovskii

---

*Extended, corrected version: [labs.suverse.io/news/iosix-pt30-protocol-reverse-engineering](https://labs.suverse.io/news/iosix-pt30-protocol-reverse-engineering). Source code and dataset: [github.com/sudzikcoin/iosix-pt30-protocol](https://github.com/sudzikcoin/iosix-pt30-protocol).*

*Dmitrii Sudzerovskii is the founder of [Suverse LLC](https://suverse.io), where he builds AgentOS (fleet operations) and PingPoint (load tracking).*
