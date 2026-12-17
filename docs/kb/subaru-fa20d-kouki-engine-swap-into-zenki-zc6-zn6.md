---
title: "Subaru FA20D Late-Model (Kouki) Engine Swap into an Early-model (Zenki) ZN6/ZC6 Scion FR-S or Subaru BRZ"
subtitle: Installation and Instruction Conversion procedure for swapping a 2017–2020 FA20D engine, ECM, and wiring harness into a 2013–2016 Scion FR-S or Subaru BRZ, retaining the original manual transmission
datePublished: "2026-09-13T18:10:00"
published: true
author: Ron. A (@brz_typera)
description: Step-by-step workbook for swapping a 2017–2020 "kouki" FA20D engine, ECM, and wiring harness into a 2013–2016 "zenki" ZN6 Scion FR-S or ZC6 Subaru BRZ, with factory torque specifications and immobilizer-pairing guidance.
tags:
  - zn6
  - zc6
  - fa20d
  - subaru
  - toyota
  - scion
  - engine-swap
  - drivetrain
  - immobilizer
---

<a id="introduction"></a>

## Introduction

<figure>
  <img src="/kb/subaru-fa20d-kouki-engine-swap-into-zenki-zc6-zn6/FA20-engine-top.jpg" alt="FA20D red top late-model kouki from a Subaru BRZ engine bay" />
  <figcaption>
    Figure 0: Subaru BRZ engine bay with a late-model FA20D red top kouki.
  </figcaption>
</figure>

This article describes procedures and precautions for replacing the 2013–2016
("zenki") `FA20D` engine, engine control module, and engine wiring harness of a
`ZN6` Scion FR-S or `ZC6` Subaru BRZ with the 2017–2020 ("kouki") `FA20D`
engine, ECM, and harness from a later `ZN6`/`ZC6` donor. The recipient's own
manual transmission, clutch hydraulics, axles, and body wiring stay in the car.
Read it before beginning work.

**Read this before you source a donor.** The reason DIY attempts at this swap stall
is almost always due to electical/ECU issues. The engine ECM, the
vehicle's immobilizer/Smart Entry hardware, the ignition keys, and quite
possibly the dash cluster form a single matched security set on this platform,
and the factory ECM is locked against exactly the
cross-VIN, cross-generation pairing this swap needs. Unlocking it means
dealer-only registration tooling, or reverse-engineering a security scheme
Subaru and Toyota have never published. Keeping the factory ECM can
therefore drag the instrument cluster into the job as well, which means pulling
the dash and inheriting the donor's odometer reading.
**This document suggests a standalone ECU** ([Phase 2, Option B](#phase-2))
rather than the factory one, because for most builders that R&D/tooling/dealer
barrier is inaccessible or takes more time. A factory ECU approach is also described.

This document is assembled from two factory workshop
manuals, and from
`ft86club.com` build threads, some of which document a professional mechanic's
completed cross-generation swap.

The following symbols are displayed for important points, which must be
observed.

| Note       |                                                                                                    |
| :--------- | :------------------------------------------------------------------------------------------------- |
| ☠️ Warning | Safety precautions that must be observed (Improper handling may result in death or serious injury) |
| ⚠️ Warning | For your safety and that of your vehicle (mishandling may result in injury or accident)            |
| ☝️ Advice  | Describes information that is useful for performing the work efficiently                           |

Source markers are displayed for every specification.

| Marker    | Meaning                                                                                                                                                                                                   |
| :-------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `[RM-Z]`  | 2012–2013 Subaru BRZ factory service manual set (zenki) — Engine Mechanical, Electrical Wiring, Transmission, Quick Reference Index                                                                       |
| `[RM-K]`  | 2017 Subaru BRZ factory service manual `G4440BE` (kouki) — a single scanned combined manual, OCR'd by chapter for this document. Cited by PDF page and section code (e.g. `ES-685`)                       |
| `[EWD-K]` | 2017–2020 Subaru BRZ Electrical Wiring Diagram `G4450BE` (kouki) — a true factory EWD, separate from the combined repair manual above, with full routing diagrams and a connector list. Cited by PDF page |
| `[C]`     | Community-reported, mainly `ft86club.com` forum threads. **Verify by trial fit or measurement before relying on it**                                                                                      |
| `[PC]`    | Personal communication with a named platform specialist, by phone or in person. Attributed by name and shop where possible                                                                                |

<details>
  <summary>⚠️ Warning — General</summary>

- This conversion is not emissions-certified as a unit, even though donor and
  recipient share the same `FA20D` displacement and architecture. The model-year
  emissions certification does not automatically carry over between MY2013–2016
  and MY2017–2020 calibrations. OBD-II readiness monitors, local inspection
  requirements, and any engine-change approval process are the installer's
  responsibility.
- **The hardest part of this swap is not mechanical — see the immobilizer
  note above.** Read [Phase 2](#phase-2) in full, and decide your immobilizer
  strategy, **before** you buy a donor. The registration procedure that would
  let you keep the factory ECM is gated behind dealer-only tooling and a
  "REGISTRATION MANUAL FOR IMMOBILIZER" that isn't published in either factory
  manual set consulted for this document `[RM-K]`.
- The descriptions in this manual are intended for automobile mechanics or
  persons with basic knowledge of maintenance. Do not attempt this conversion by
  inexperienced persons only.

</details>

### Summary of the Conversion

**Why.** The zenki and kouki `FA20D` share the same 2.0ℓ naturally-aspirated
flat-four architecture, this is not a displacement swap, and it does not chase
big power. It makes economic sense under one specific condition: a
running or rebuildable **kouki-generation `FA20D`, complete with its harness
and ECM, is cheap and available** off a salvage donor with a totalled body,
for example, **and you already have a healthy zenki chassis** you have no
interest in parting with.

**Why this document suggests a standalone ECU.** Keeping a factory ECM on an
early-model chassis asks for three things a home build rarely has: **R&D**
time to reverse-engineer an unpublished immobilizer/registration scheme,
**tooling** to do that reverse-engineering, or **dealership-only registration
tooling** to do it the documented way. None of that is cheap in
time or money, and a botched attempt risks a car that intermittently won't
start. That's why this document defaults to a standalone ECU rather than the
factory one. **[Phase 2, Option B](#phase-2)** covers the standalone-ECU route
this document treats as the default; **Option C** is there for builders who do
have dealer-level access and want to keep the factory ECM anyway.

The work divides into five stages.

- **Source a complete, matching donor.** One donor car, one model year, engine
  and harness and ECM together. See [Phase 0](#phase-0) and why "one donor"
  matters more here than it did for other swaps.
- **Decide the immobilizer strategy.** This has to happen before teardown, not
  after — and for most builders it means budgeting for a standalone ECU rather
  than the factory one. See [Phase 2](#phase-2).
- **Harvest the donor** — engine, harness, ECM, and (only if pursuing
  [Phase 2, Option C](#phase-2)) its keys and security components, as matched,
  un-cut assemblies.
- **Install into the recipient** on the recipient's own mounts and against the
  recipient's own manual transaxle — the bellhousing interface is unchanged
  across both generations `[RM-K]`.
- **Wire it in and commission it** — the charging-system protocol change is the
  one documented wiring gotcha specific to this generation gap, and the
  engine-to-body harness junction is the one nobody has mapped.

---

<a id="contents"></a>

## Table of Contents

- [Introduction](#introduction)
- [Compatible Vehicle Models](#compatible-vehicles)
- [Parts Manifest](#parts-manifest)
- [Tool Manifest](#tool-manifest)
- [Installation Precautions (For Installers)](#precautions)
- [Work Procedure](#work-procedure)
  - [Phase 0 — Donor inspection](#phase-0)
  - [Phase 1 — Donor harvest](#phase-1)
  - [Phase 2 — Immobilizer strategy](#phase-2)
  - [Phase 3 — Recipient preparation](#phase-3)
  - [Phase 4 — Mechanical installation](#phase-4)
  - [Phase 5 — Wiring integration](#phase-5)
  - [Phase 6 — Commissioning](#phase-6)
- [Post-installation Checks and Precautions](#post-install)
- [Troubleshooting](#troubleshooting)
- [References](#references)

---

<a id="compatible-vehicles"></a>

## Compatible Vehicle Models

### Recipient Vehicle — "Zenki"

| Item              | Specification                                                                |
| :---------------- | :--------------------------------------------------------------------------- |
| **Applied model** | `ZN6` (Scion FR-S) or `ZC6` (Subaru BRZ)                                     |
| Model-year letter | `A`–`D` in the applied-model code — 2012/03 through 2016/07 production `[C]` |
| Engine            | `FA20D` 2.0ℓ DOHC, naturally aspirated                                       |
| Transaxle         | `TL70` 6-speed manual — retained (not part of this conversion)               |

☝️ Advice: Scion badged this chassis "FR-S"; Subaru badged it "BRZ." Both are the
same `ZN6`/`ZC6` platform and take the same engine, harness, and ECM (the badge
does not change anything in this document).

### Donor Vehicle — "Kouki"

| Item              | Specification                                                                                                               |
| :---------------- | :-------------------------------------------------------------------------------------------------------------------------- |
| **Applied model** | `ZN6` (**Toyota 86** — Scion was discontinued in 2016, so the 2017+ Toyota-badged car is not an FR-S) or `ZC6` (Subaru BRZ) |
| Model-year letter | `E`–`H` — production from 2016/07 through the platform's final MY2020, marketed in the US as the **"2017-2020 BRZ"** `[C]`  |
| Engine            | `FA20D` 2.0ℓ DOHC, naturally aspirated (same displacement and block family as zenki)                                        |
| Transaxle         | `TL70` 6-speed manual — **not used**; the recipient's own transaxle stays in the car                                        |

⚠️ Warning: **Prefer a manual-transmission donor, and confirm the swap thread
you're following used one too.** Community reports indicate automatic-transmission
cars received only a partial subset of the kouki-generation revisions `[C]` —
this document assumes an M/T donor throughout.

<details open>
  <summary>⚠️ Warning — insist on one donor, one model year</summary>

This is the single most important sourcing rule in this document, and it
exists because the generation gap is not clean.

A `ft86club.com` poster who had already completed this class of swap put it
plainly: _"the engine loom from an early 2012/2013 motor is different to the
later 2015/2016 motor and... the 2017 motor is quite different again"_ `[C]`.
That is at least **three** harness sub-generations across zenki alone, before
kouki is even considered. Buying an engine from one car and a harness or ECM
from another — even both nominally "zenki" or both nominally "kouki" — risks
combinations nobody has verified.

**Buy one complete, running donor**, and take the engine, the ECM, and the
engine harness from that one car. Whether you also need the donor's
immobilizer components and keys depends on which [Phase 2](#phase-2) strategy
you pick: **Option C** needs them, harvested from the same donor as the ECM
so the whole security set stays factory-matched; **Option A** instead reuses
the **recipient's own** immobilizer module, dash cluster, and keys, and needs
nothing immobilizer-related from the donor at all; **Option B** (standalone
ECU) needs neither. Record the donor's full VIN and decode its model-year
letter before you commit to the purchase.

</details>

<details>
  <summary>⚠️ Warning — do not attempt to mix generations of ECU and sensors</summary>

A `ft86club.com` thread citing Subaru's own documented changed-parts list for a
cross-generation swap lists: _"Changed fuel pressure sensor, changed specs of
cam angle sensor plate, changed specs of crank angle sensor, changed shape of
crank angle sensor plate, changed engine harness, changed alternator, etc."_
`[C]`. A professional mechanic who performed the reverse-direction swap (a
newer long block onto an older ECU) had to source and fit, piece by piece, "the
reluctor wheels on all the cam gears," "the crank trigger ring that goes
between the flywheel and crankshaft," "the crank sensor bracket that bolts to
the back of the block," and an older-generation DI fuel rail — specifically
_because_ he kept the older ECM `[C]`. Another contributor on the same thread
was blunter: _"The cam and crank sensor plates from 2017 will confound a 2016
ECU"_ `[C]`.

This document's whole strategy is to avoid that piecemeal path by taking the
**entire** kouki engine + harness + ECM + sensor set together, matched, from
one donor — never pairing a kouki ECM with zenki sensors or vice versa.

You _can_ piecemeal swap it, but its more work.

</details>

---

<a id="parts-manifest"></a>

## Parts Manifest

### ① Harvested from the donor vehicle

| No. | Product name                                          | Qty | Notes                                                                                                                                                                                                                                                                                                                                |
| --: | :---------------------------------------------------- | :-- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   ① | `FA20D` engine assembly, dressed                      | 1   | Complete long block with intake, DBW throttle body, exhaust manifold, alternator                                                                                                                                                                                                                                                     |
|   ② | Engine control module (ECM)                           | 1   | 4 connectors, `A33`–`A36` `[RM-K]`. The `A` prefix means these land on the **Engine Room Main Wire** `[RM-Z]` — unplug the ECM from the donor's; ③ is mandatory, ④ is not. Same connector naming as zenki, **not interchangeable calibration**                                                                                       |
|   ③ | **Engine Wire** (the on-engine harness)               | 1   | Parts from the Engine Room Main Wire at `AC1` (54-pin, black) and `AC2` (8-pin, gray) at the engine unit `[RM-Z]`. Do not cut                                                                                                                                                                                                        |
|   ④ | Donor's **Engine Room Main Wire**                     | 0–1 | ⚠️ **Optional** — `AC1`/`AC2`/`AD1`/`AD2`/`AD3`/`DA1`/`DA2`/`DA3` and the ECM's own connectors are cavity-for-cavity identical to zenki's `[EWD-K]`, so the recipient's own Engine Room Main Wire can be reused instead; see [Phase 1, (1.3)](#phase-1). Keep this one only if not reusing the recipient's — see [Phase 5](#phase-5) |
|   ⑤ | Crankshaft position sensor + crank angle sensor plate | 1   | ⚠️ **The plate is a separate part, mounted between crank and flywheel, not the sensor itself** `[RM-K]` — see [Phase 4](#phase-4)                                                                                                                                                                                                    |
|   ⑥ | Camshaft/VVT position sensors                         | 4   | One per bank per cam. Comes with the harness, do not substitute zenki units `[RM-K]`                                                                                                                                                                                                                                                 |
|   ⑦ | Knock sensors                                         | 2   | One per bank `[RM-K]`                                                                                                                                                                                                                                                                                                                |
|   ⑧ | Camshaft timing oil control valves                    | 4   | One per bank per cam                                                                                                                                                                                                                                                                                                                 |
|   ⑨ | Flywheel (M/T)                                        | 1   | Carries the crank angle sensor plate — must come from the donor, matched to ⑤ `[RM-K]`                                                                                                                                                                                                                                               |
|   ⑩ | Clutch cover / pressure plate                         | 1   | Physically interchangeable across generations — see [Phase 4](#phase-4) for whether to reuse the recipient's own                                                                                                                                                                                                                     |
|   ⑪ | Fuel pressure sensor and DI fuel rail                 | 1   | Generation-specific; take the donor's, do not mix with zenki-generation parts `[C]`                                                                                                                                                                                                                                                  |
|   ⑫ | Immobilizer/Smart Entry components                    | —   | **Only if pursuing the "bring the whole security set" path** — see [Phase 2](#phase-2)                                                                                                                                                                                                                                               |
|   ⑬ | At least one working ignition key                     | ≥1  | **Only if pursuing the "bring the whole security set" path** — see [Phase 2](#phase-2)                                                                                                                                                                                                                                               |

### ② Retained from the recipient vehicle

| No. | Product name                                    | Notes                                                                                                                                                |
| --: | :---------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------- |
|   ⑭ | `TL70` manual transaxle                         | Bellhousing bolt pattern is unchanged across generations — **3 bolts and 2 nuts, 50 N·m** `[RM-K]` — see [Phase 4](#phase-4)                         |
|   ⑮ | Front and rear engine mounting insulators       | ☝️ Reused if in good condition — kouki torque values differ from the zenki figures on file, see [Phase 4](#phase-4)                                  |
|   ⑯ | Axles, front subframe/crossmember               | Unchanged                                                                                                                                            |
|   ⑰ | Body wiring harness, dash cluster, body ECU/BCM | Unchanged under [Phase 2, Option B](#phase-2). ⚠️ Under Options A/C the **dash cluster is implicated in the security set** — see [Phase 2](#phase-2) |
|   ⑱ | Clutch disc, release bearing, hydraulics        | Reusable if condition allows — see [Phase 4](#phase-4)                                                                                               |

### ③ Purchased new

| No. | Product name                                                                 | Notes                                                                                                                                                                                       |
| --: | :--------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   ⑲ | Crank/cam sensor O-rings                                                     | New each time, oil-lubricated on install `[RM-Z]` `[RM-K]`                                                                                                                                  |
|   ⑳ | Engine mount hardware                                                        | New bolts/nuts at the torques in [Phase 4](#phase-4), particularly the crossmember nuts                                                                                                     |
|  ㉑ | Automotive wiring stock, sealed terminals, inline fuses                      | **Optional** if you require the dash cluster combination meter's 'charge warning light' to work correctly. Match gauge to the circuit being fed; adhesive-lined heat-shrink on every splice |
|  ㉒ | Dielectric grease                                                            | All reconnected engine and chassis connectors                                                                                                                                               |
|  ㉓ | FIPG / gasket set as required by teardown                                    | Valve covers, oil pan, etc., depending on how far the donor engine is serviced before install                                                                                               |
|  ㉔ | **Link G5 ECU Plug-In** — **only if pursuing [Phase 2, Option B](#phase-2)** | LHD: part `241-4200`; RHD: part `241-4000` `[C]` — see [Phase 2, Option B](#phase-2) for the required PCLink trigger and DI fuel pressure sensor changes                                    |

Confirmation: Upon collecting these parts, immediately check that nothing is
damaged and that the harness has not been cut.

---

<a id="tool-manifest"></a>

## Tool Manifest

### Hand and shop tools

| Tool                                   | Tool                                       |
| :------------------------------------- | :----------------------------------------- |
| Metric socket set, 1/2" and 3/8" drive | Torque wrench, 5–25 N·m range              |
| Torque wrench, 20–90 N·m range         | Breaker bar                                |
| Engine hoist and load leveller         | Engine stand                               |
| Transmission jack                      | Connector pin release pick                 |
| Soldering iron, heat-shrink            | Multimeter, with continuity and resistance |
| Thread-locking compound                | Anti-seize compound                        |
| Catch pans, drain pans                 | Safety glasses, work gloves                |

### Scan tool

☝️ Advice: **A Subaru-capable scan tool with security/immobilizer access
(Subaru Select Monitor / SSM4, or an aftermarket equivalent with immobilizer
functions) is not optional for this conversion**, regardless of which
immobilizer strategy you pick in [Phase 2](#phase-2). The kouki factory manual
states explicitly, for ECM replacement: _"the engine control computer for
model with immobilizer is replaced, be sure to register the immobilizer
system"_ and _"do not use the one with a wrong specification"_ `[RM-K]`, and
separately: _"When replacing the engine control computer, perform registration
of the identification code. (For registration procedure, refer to
'REGISTRATION MANUAL FOR IMMOBILIZER.')"_ `[RM-K]`. **That registration manual
is not part of either factory manual set researched for this document** — plan
on a dealer, locksmith, or specialist shop for the actual registration step
unless you go the standalone-ECU route in [Phase 2](#phase-2).

---

<a id="precautions"></a>

## Installation Precautions (For Installers)

<details open>
  <summary>☠️ Warning</summary>

- **Disconnect the negative battery terminal** before beginning electrical
  work.
- Allow the exhaust system to cool fully before removal.
- Depressurise the fuel system before disconnecting the fuel line.

</details>

<details open>
  <summary>⚠️ Warning</summary>

- **Do not attempt a first start until your immobilizer strategy is fully
  resolved.** A mismatched ECM/immobilizer/key set will not start the car, and
  repeated failed start attempts on some immobilizer systems can trigger a
  security lockout requiring dealer intervention. Read [Phase 2](#phase-2)
  before you connect the battery.
- **Do not carry a torque spec from one generation to the other without
  checking this document.** Several kouki mount torques found in the factory
  manual (see [Phase 4](#phase-4)) do not match the zenki
  figure available — use the kouki values, since the mounts you're torquing are
  matched to the kouki engine going in.
- Photograph every connector, ground strap, and bracket before disconnecting
  it, and label every harness branch as you free it.
- Apply dielectric grease to all engine connectors on reassembly.

</details>

<details open>
  <summary>☝️ Advice</summary>

- Confirm your donor's exact model-year letter and immobilizer variant (ID Code
  Box with Smart Entry, or Transponder Key ECU without) before removing
  anything — both exist on this platform `[RM-Z]` `[RM-K]`, and your strategy in
  [Phase 2](#phase-2) depends on which one you have.
- Take the donor's alternator **and its Battery Sensor** (see: Figure 7, `A78`) along with
  the engine. The kouki charging system replaces zenki's analog alternator
  lamp-control wire with a LIN-bus alternator and battery sensor reporting to
  the ECM, which then signals charge status over body CAN instead `[EWD-K]` —
  see [Phase 5](#phase-5).

</details>

---

<a id="work-procedure"></a>

## Work Procedure

<a id="phase-0"></a>

### Phase 0 — Donor Inspection

<figure>
  <img data-pending-src="/kb/subaru-fa20d-kouki-engine-swap-into-zenki-zc6-zn6/figure-01.jpg" src="/kb/no-image-available.svg" alt="Donor kouki-generation Toyota 86 or Subaru BRZ engine bay before teardown" />
  <figcaption>
    Figure 1: The donor kouki FA20D. Photograph the ECM connectors, the
    alternator, and the crank sensor mounting location before anything is
    disconnected.
  </figcaption>
</figure>

(0.1) Record the donor VIN and decode the applied-model code to confirm it
falls in the `E`–`H` model-year-letter range.

(0.2) Confirm the engine is `FA20D` and the transaxle is manual. A manual
donor is assumed for the rest of this document.

(0.3) **Identify the donor's immobilizer variant** — `ID Code Box` (fitted with
Smart Entry & Start) or `Transponder Key ECU Assembly` (without) `[RM-Z]`
`[RM-K]`. This determines which branch of [Phase 2](#phase-2) applies.

(0.4) **Verify the donor runs, using the seller's key.** Perform a compression
test and, if possible, a leakdown test. Scan for stored trouble codes and
photograph the results.

(0.5) Photograph and label every connector, ground, and bracket, with
particular attention to the ECM's four connectors (`A33`–`A36`) and the
alternator's charging-control wiring.

---

<a id="phase-1"></a>

### Phase 1 — Donor Harvest

(1.1) Remove the battery. Drain the engine oil and coolant.

(1.2) Harvest in the following order:

| Item                                                                               | Disposition                                                                                 |
| :--------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ |
| **Engine Wire** (on-engine harness), uncut                                         | **Keep**                                                                                    |
| **ECM**, unplugged from the donor's Engine Room Main Wire                          | **Keep** — mandatory, paired to the Engine Wire's crank sensor `[RM-Z]`                     |
| Donor's **Engine Room Main Wire** (harness wired to headlights)                    | **Optional** — skip if reusing the recipient's; see (1.3)                                   |
| Engine assembly, dressed (intake, DBW throttle body, exhaust manifold, alternator) | **Keep**                                                                                    |
| Crankshaft and camshaft position sensors                                           | **Keep**                                                                                    |
| Knock sensors, OCV assemblies                                                      | **Keep**                                                                                    |
| Fuel pressure sensor, DI fuel rail                                                 | **Keep**                                                                                    |
| Flywheel                                                                           | **Keep** — carries the crank angle sensor plate                                             |
| Clutch cover / pressure plate                                                      | Keep — see [Phase 4](#phase-4) for whether it's needed                                      |
| Immobilizer components and at least one key                                        | **Keep only if pursuing the "bring the whole security set" path** — see [Phase 2](#phase-2) |

(1.3) **Take Engine Wire harnesses**, and optionally the Engine Room Main Wire.
The ECM's `A33`–`A36` connectors land
on the **Engine Room Main Wire**, which runs from the engine bay through the
cowl to behind the donor's instrument panel `[RM-Z]`. The **Engine Wire** is
the separate engine harness sitting atop the engine that parts from it at `AC1`
and `AC2` at the engine unit.

Make sure you pull the ECM from the kouki donor, as the ECM and engine wire are paired.
See [Phase 5](#phase-5) for the connector table and figures.

⚠️ Warning: Pulling only the Engine Wire (on-engine harness) leaves the ECM's
own harness in the donor. Confirm you have both before the shell is scrapped.

☝️ Advice: **Keeping the recipient's zenki Engine Room Main Wire in place,
rather than pulling the donor's, is the simpler path** — it's already routed
through the cowl to the ECM position, so there's one less harness to free
and re-route. This works because `AC1`, `AC2`, `AD1`/`AD2`/`AD3`,
`DA1`/`DA2`/`DA3`, and the ECM's own `A33`–`A36` connector shells are all
cavity-for-cavity identical between zenki and kouki `[EWD-K]` — see
[Phase 5, (5.2)](#phase-5) — so the recipient's own zenki Engine Room Main
Wire will physically accept a kouki ECM and will mate correctly to a kouki
Engine Wire at `AC1`/`AC2`. **The pairing that actually can't be mixed is the
ECM and the crankshaft position sensor.** The kouki ECM's crank-signal inputs
(`AC1` pins 3/14) are wired for a 3-wire Hall-effect sensor; a zenki ECM's
inputs on those same cavities expect a 2-wire floating differential
magnetic-pickup signal instead — see [Phase 5, (5.4)](#phase-5) for the full
trace. A kouki ECM will not read a zenki crank sensor correctly, and a zenki
ECM will not read a kouki one. This constraint only bites if
[Phase 2](#phase-2), Option A or C, keeps the factory kouki ECM. Under
Option B (standalone ECU), the crank-trigger input type is a software
setting (already covered in Option B's PCLink notes), so the ECM/sensor
pairing requirement doesn't apply the same way — the donor's Engine Room
Main Wire becomes optional there, kept mainly for convenience rather than
necessity.

(1.4) Remove the engine, out the front, without disturbing the donor's own
transaxle — the donor's `TL70` is not needed.

(1.5) Separate the engine from the donor's transaxle. Recover the flywheel with
the engine side.

⚠️ Warning: Photograph the crank angle sensor plate's orientation before removing
the flywheel — it is aligned to the crankshaft with a locating pin `[RM-K]`, and
losing track of its index makes reassembly slower, not impossible.

---

<a id="phase-2"></a>

### Phase 2 — Immobilizer Strategy

☝️ Advice: **Decide this before you buy a donor, not after you've torn one
down.** Everything else in this document assumes you have already made this
choice.

On this platform, the ECM, the immobilizer/Smart Entry hardware, and the
ignition key(s) form a single matched security set. The kouki
factory manual confirms the security design: a
`Certification ECU` (Smart Key ECU) collates an encrypted ID exchange with the
key and _"sends them to the engine control computer"_ `[RM-K]`, and an ECM swap
requires registration via a "REGISTRATION MANUAL
FOR IMMOBILIZER" that is **not included in either factory manual set** consulted
for this document `[RM-K]`.

Three strategies are documented or reported in the community. None is a clean
"just plug it in."

<details open>
  <summary>Option A (Not fully confirmed) — resync the kouki ECM into the existing zenki security set via ODB-II jumper procedure</summary>

Attempt to register the donor's ECM against the recipient's existing
immobilizer module, dash cluster, and keys, via dealer or SSM4 tooling. **This
is the least-verified option.**

A mechanic on a separate completed swap thread
warned generally that _"slapping ECUs around... prepare to deal with the
engine immobiliser not wanting to go"_ `[C]`.

The full step-by-step
procedure, including the factory connector diagram for the exact cavities, is
in [Phase 6, Option A](#phase-6-obdii-pin-jump) — read it in full, and don't
attempt it until you reach that step.

⚠️ Warning: **This jumper procedure is only confirmed same-generation.** No thread
found during research reports anyone actually using it across the 2016/2017
(zenki/kouki) boundary — every confirmed success described is one 2012–2016
ECU swapped for another, or one 2017-2020 ECU for another.

The same poster who
describes the jumper procedure separately states, about calibration rather
than registration, that _"the 2017 ecu ROM's/calid is not compatable with
2016 or earlier cars and earlier ecu rom's/calid is not compatable with 2017
cars... you wont get a 2017 car to start on earlier than 2017 rom, and you
wont get an early car to work on 2017"_, while also noting uncertainty about
whether the jumper procedure itself still applies to a MY2017+ ECU `[C]`.
That's a different failure mode (calibration, not security registration),
but it's one more sign that the 2016/2017 generation boundary is exactly
where this platform's factory assumptions are already known to break down.

☝️ Advice: **Treat the jumper procedure as an unverified lead for this specific
cross-generation pairing**, not a confirmed method — verifying whether it
actually registers a kouki ECM into a zenki security set is work the builder
has to do, ideally with a fallback plan (e.g. Option B) if it doesn't work.

</details>

<details open>
  <summary>Option B — bypass with a standalone ECU (highest parts cost)</summary>

Replace the factory ECM entirely with a plug-in aftermarket standalone ECU that
has no immobilizer dependency — the **[Link G5 ECU Plug-In, part `241-4200`](https://dealers.linkecu.com/GT86-LHD)**
is an existing plug-in solution for this exact platform `[C]`. This sidesteps
the whole security-set problem, at the cost of losing the factory ECM's
calibration and requiring a professional tune, plus the price of the
standalone ECU itself — the largest single parts expense of the three options.
This is the option most DIY-accessible: Options A and C both need
dealer-level registration tooling that is simply out of reach for most home
mechanics `[C]`.

☝️ Advice: **The dash cluster question is the strongest single argument for
this option.** Because a standalone ECU has no immobilizer dependency at all,
there is no security set to satisfy, so the unresolved question of whether the
cluster must be swapped alongside the ECM and immobilizer module (see
[Option C](#phase-2)) simply does not arise. The recipient's own cluster
stays in the dash, its odometer stays honest, and the dash never has to come
apart. Options A and C both leave that question open, and answering it wrongly
means either a car that will not start or a mileage discrepancy you cannot
undo.

</details>

<details>
  <summary>Option C — bring the whole donor security set (most labor)</summary>

Harvest the donor's ECM, its immobilizer module (`ID Code Box` or `Transponder
Key ECU Assembly`), and at least one of its working keys, and have a dealer or
locksmith register that **complete, already-matched set** into the recipient
body via SSM4 or equivalent. This keeps the engine-side and immobilizer-side
components matched to each other exactly as the donor manufacturer paired
them — you are asking the shop to introduce one new matched set into the car,
not to re-pair mismatched components. Of the three options, this is the most
labor-intensive: it requires harvesting and handling extra donor components
beyond the engine itself, and potentially pulling the recipient's dash — see
below.

⚠️ Warning: This still requires professional registration equipment and time at
a dealer or specialist, and depends on whether that shop's tooling supports
introducing a full donor security set into a different VIN. Confirm this with
the shop before committing to sourcing keys and modules from the donor.

⚠️ Warning: **What counts as the "whole" set is not settled, and the dash
cluster is the open question.** The community description of the security set
quoted above names the dash cluster alongside the immobilizer module and the
ECM `[C]`, and a separate thread reports that **the ECM and the cluster each
store mileage, which is cross-checked** `[C]`. Neither factory manual section
reviewed for this document names the combination meter as a security-set
member. They describe the `Certification ECU`/`ID Code Box`/`Transponder Key
ECU` exchanging encrypted IDs with the ECM, and stop there `[RM-K]`.

This matters because it changes the size of the job. If the cluster must come
along, this option also means pulling the recipient's dash, and it imports the
**donor's odometer reading** into your car, which carries titling and
disclosure consequences in most jurisdictions and is not a step to take
casually. **Resolve this with your registering dealer or locksmith before
buying anything**, and treat the parts list below as the minimum rather than
the confirmed complete set.

</details>

---

<a id="phase-3"></a>

### Phase 3 — Recipient Preparation

(3.1) With the immobilizer strategy from [Phase 2](#phase-2) settled, remove
the recipient's zenki engine following the standard factory procedure —
battery, fluids, intake, exhaust, engine harness connectors (labelled per
[Phase 1](#phase-1) conventions), mounts, and the engine-to-transaxle bolts.

(3.2) Leave the transaxle, clutch hydraulics, axles, and subframe in place.

(3.3) Inspect the recipient's engine mount insulators for condition. They are
reused unless damaged — see [Phase 4](#phase-4) for the torque values to apply
on reinstall.

---

<a id="phase-4"></a>

### Phase 4 — Mechanical Installation

<figure>
  <img data-pending-src="/kb/subaru-fa20d-kouki-engine-swap-into-zenki-zc6-zn6/figure-02.jpg" src="/kb/no-image-available.svg" alt="Kouki FA20D long block being lowered onto the recipient's engine mounts" />
  <figcaption>
    Figure 2: The kouki long block on the hoist, ready to mate to the
    recipient's TL70 transaxle.
  </figcaption>
</figure>

(4.1) Mate the flywheel harvested with the donor engine to the crankshaft,
respecting the crank angle sensor plate's original index. Torque the flywheel
bolts to **85 N·m {867 kgf·cm, 62.7 ft·lbf}**, 8 bolts `[RM-K]`.

(4.2) Fit the clutch cover / pressure plate. The kouki factory manual gives 6
bolts at **16 N·m {163 kgf·cm, 11.8 ft·lbf}** `[RM-K]`.

☝️ Advice: the recipient's
own clutch disc, release bearing, and pressure plate can be reused here if
condition allows — this interface has not changed between generations.

(4.3) Mate the engine to the recipient's `TL70` transaxle. The bellhousing
fastens with **3 bolts and 2 nuts at 50 N·m {510 kgf·cm, 36.9 ft·lbf}** `[RM-K]`.

(4.4) Lower the assembly onto the recipient's engine mount insulators. Torque
to the **kouki** values, since the incoming engine and its mount bosses are
kouki-generation:

| Joint                                        | N·m | kgf·cm | ft·lbf | Notes                                                                                                                              | Source   |
| :------------------------------------------- | --: | -----: | :----- | :--------------------------------------------------------------------------------------------------------------------------------- | :------- |
| Front engine mounting insulator, 4 bolts     |  35 |    357 | 25.8   |                                                                                                                                    | `[RM-K]` |
| Rear engine mounting insulator No.1, 4 bolts |  40 |    408 | 29.5   |                                                                                                                                    | `[RM-K]` |
| Engine rear mounting member, bolts           |  65 |    663 | 47.9   | ×4                                                                                                                                 | `[RM-K]` |
| Engine rear mounting member, nuts            |  55 |    561 | 40.6   | ×2                                                                                                                                 | `[RM-K]` |
| Front crossmember sub-assembly, nuts         |  60 |    612 | 44.2   | **New nuts** — general subframe reinstall spec, unrelated to the mounts above but listed here since it's disturbed during this job | `[RM-K]` |

(4.5) Reconnect exhaust, intake, and any hoses freed in [Phase 3](#phase-3).

---

<a id="phase-5"></a>

### Phase 5 — Wiring Integration

(5.1) Join the **Engine Wire** to **Engine Room Main Wire**
at `AC1` and `AC2` at the engine unit.

(5.2) **Understand where the harnesses actually part company.** There is no
single "firewall connector" on this chassis. The zenki wiring diagram names
each harness separately and tables every joining connector `[RM-Z]`:

<figure>
  <img src="/kb/subaru-fa20d-kouki-engine-swap-into-zenki-zc6-zn6/zenki-wiring-routing-engine-bay.png" alt="Subaru factory electrical wiring routing diagram of the ZC6 engine bay, showing the locations of connectors AB1, AC2, AC1, AL2, AL1, C1 and Cd1 joining the Engine Wire, No. 1 Engine Wire, No. 2 Engine Room Wire, Transmission Wire and Engine Room Main Wire" />
  <figcaption>
    Figure 3: Engine-bay harness-joining connectors. Note that the
    <strong>Engine Wire</strong> and the <strong>Engine Room Main Wire</strong>
    are separate harnesses, parting at <code>AC1</code>.
    <code>2013 Subaru BRZ Electrical Wiring.pdf</code>, page 46.
  </figcaption>
</figure>

<figure>
  <img src="/kb/subaru-fa20d-kouki-engine-swap-into-zenki-zc6-zn6/zenki-wiring-routing-instrument-panel.png" alt="Subaru factory electrical wiring routing diagram of the ZC6 instrument panel, showing connectors AD1, AD2, AD3, DA1, DA2 and DA3 joining the Engine Room Main Wire to the Instrument Panel Wire, plus ground point locations" />
  <figcaption>
    Figure 4: Instrument-panel harness-joining connectors. The Engine Room Main
    Wire meets the Instrument Panel Wire at <code>AD1</code>, <code>AD2</code>,
    <code>AD3</code>, <code>DA1</code>, <code>DA2</code> and <code>DA3</code>.
    <code>2013 Subaru BRZ Electrical Wiring.pdf</code>, page 47.
  </figcaption>
</figure>

| Connector | Cavities | Joins                                          | Location                       | Unchanged on kouki?                                                                                                |
| :-------- | -------: | :--------------------------------------------- | :----------------------------- | :----------------------------------------------------------------------------------------------------------------- |
| `AC1`     |       54 | Engine Room Main Wire ↔ **Engine Wire**       | **Engine Unit** — black shell  | Yes — identical cavity diagram `[EWD-K]`                                                                           |
| `AC2`     |        8 | Engine Room Main Wire ↔ Engine Wire           | Engine Unit — gray shell       | Yes — identical cavity diagram `[EWD-K]`                                                                           |
| `AL2`     |        8 | Engine Room Main Wire ↔ Transmission Wire     | Dash Panel — gray shell        | Yes — identical cavity diagram `[EWD-K]`                                                                           |
| `AD1`     |       48 | Engine Room Main Wire ↔ Instrument Panel Wire | Cowl Side Panel RH             | Yes — same 48-cavity shell, and the ECM main-relay/ignition-sense circuit through it matches pin-for-pin `[EWD-K]` |
| `AD2`     |       48 | Engine Room Main Wire ↔ Instrument Panel Wire | Instrument Panel Reinforcement | Yes — same 48-cavity shell, and body-CAN `CANH`/`CANL` land on the same pins 21/39 in both generations `[EWD-K]`   |
| `AD3`     |        4 | Engine Room Main Wire ↔ Instrument Panel Wire | Cowl Side Panel LH             | Yes — identical cavity diagram `[EWD-K]`                                                                           |
| `DA1`     |       22 | Instrument Panel Wire ↔ Engine Room Main Wire | Behind Glove Box               | Yes — identical cavity diagram `[EWD-K]`                                                                           |
| `DA2`     |        6 | Instrument Panel Wire ↔ Engine Room Main Wire | Around A/C Unit                | Yes — identical cavity diagram `[EWD-K]`                                                                           |
| `DA3`     |        4 | Instrument Panel Wire ↔ Engine Room Main Wire | Behind Glove Box               | Yes — identical cavity diagram `[EWD-K]`                                                                           |

One consequence matters for this swap.

**`AC1` is the practical engine-harness disconnect**, not anything at the
firewall. At 54 cavities it is the largest connector in the zenki manual, and
it separates the **Engine Wire** from the **Engine Room Main Wire** at the
engine unit `[RM-Z]`.

<details>
  <summary>☝️ Advice — Proof the connector shells are unchanged across the generation gap</summary>

**The connector shells at every cross-generation joint are unchanged**,
confirmed directly against the 2017–2020 ZN6/ZC6 Electrical Wiring Diagram
`G4450BE` (kouki), a true EWD separate from the combined repair manual.

<figure>
  <img src="/kb/subaru-fa20d-kouki-engine-swap-into-zenki-zc6-zn6/kouki-wiring-routing-engine-bay.png" alt="Subaru kouki factory electrical wiring routing diagram of the ZC6/ZN6 engine bay, showing the same connector codes AB1, AC2, AC1, AL2, AL1, C1 and Cd1 as the zenki diagram" />
  <figcaption>
    Figure 5: The kouki equivalent of Figure 3 — same connector codes, same
    harness names, at the same locations. <code>2018 Subaru BRZ Electrical
    Wiring.pdf</code>, page 46 `[EWD-K]`.
  </figcaption>
</figure>

<figure>
  <img src="/kb/subaru-fa20d-kouki-engine-swap-into-zenki-zc6-zn6/kouki-wiring-routing-instrument-panel.png" alt="Subaru kouki factory electrical wiring routing diagram of the ZC6/ZN6 instrument panel, showing connectors AD1, AD2, AD3, DA1, DA2 and DA3 joining the Engine Room Main Wire to the Instrument Panel Wire" />
  <figcaption>
    Figure 6: The kouki equivalent of Figure 4. <code>2018 Subaru BRZ
    Electrical Wiring.pdf</code>, page 47 `[EWD-K]`.
  </figcaption>
</figure>

Checked directly against the kouki Connector List section (`K`, page 418
onward) and compared cavity-by-cavity against the zenki Connector List (`K`,
page 400 onward): the **cavity diagrams for `AC1`, `AC2`, `AL1`, `AL2`, `Cd1`,
`AD1`, `AD2`, `AD3`, `DA1`, `DA2` and `DA3` are identical** between the two
model years — same shell colors, same cavity counts, same cavity numbering
`[EWD-K]`. The ECM's own connector lettering is also unchanged: `A33(A)`,
`A34(B)`, `A35(C)`, `A36(D)` in both manuals.

Two complete circuits were traced pin-for-pin across this boundary to confirm
the cavity match isn't just a coincidence of shell geometry:

- **ECM main relay / ignition-sense circuit** (zenki page 101, kouki page
  107): `AD1` pin 12, the noise filter, the `A9(A)` junction connector, the
  `SSHUT` pin on ECM connector `C` and the `IGSW` pin on ECM connector `A` are
  wired identically, down to the wire colors, in both manuals `[EWD-K]`.
- **Crankshaft position sensor circuit** (zenki page 109, kouki page 355) —
  see [Phase 5, (5.4)](#phase-5) below for what this one actually shows, which
  is more interesting than a plain match.

**One real difference surfaced**: zenki's instrument-panel routing diagram
lists a `DD1` connector that **does not appear anywhere in the kouki manual**
— not in the routing diagram, not in the Connector List, not once in 422
pages `[EWD-K]`. Tracing `DD1` in the zenki manual (page 374) shows it is a
body-ground splice feeding the seat heater switches and a door-lock release
button — unrelated to the engine/ECM circuits this swap touches, so its
disappearance doesn't bear on engine-harness compatibility, but it confirms
the two harnesses are not pin-for-pin identical in every respect, only at the
connectors this swap actually crosses. Separately, the kouki routing diagram
draws `AD1` and `AD2` on opposite sides of the car from where the zenki
diagram draws them; the circuits traced above show the same circuits (ECM
relay sense on `AD1`, body CAN on `AD2`) land on the same-named connector in
both manuals, so this reads as the illustrator redrawing which side of the
page the leader line points to, not an actual renumbering — but it's the kind
of detail worth a physical double-check at the bench, not blind trust in the
diagram.

</details>

(5.3) **Battery & Alternator charging differences / Nothing to wire here.**
The kouki engine harness and alternator can be
used as-is — charging works with nothing extra connected, confirmed by Andy
at AS Motorsports `[PC]`, and no body-harness wiring changes are needed either.
The only consequence is cosmetic: **the combination meter's charge-warning
light will never illuminate**, because the kouki alternator no longer sends
the signal the zenki cluster is wired to watch, and the zenki cluster has no
way to read a charge message over CAN instead. That's true whether the
factory kouki ECM or a standalone ECU ends up running the engine. There is
nothing mandatory to do about this — it's a dash-light loss, not a charging
fault — unless the builder specifically wants that light working, in which
case see the optional fix below.

<details>
  <summary>☝️ Advice — Why the battery charge dash light goes dark, and how to get it back if you want it</summary>

Kouki manages charging and the dash charge indication differently from
zenki, end to end. Here is the whole loop, traced through the kouki EWD:

- **Zenki (analog, self-contained):** the alternator is a classic 3-terminal
  `B`/`S`/`L` unit. `S` senses battery voltage, `L` is a lamp-control output
  that also provides initial field excitation through the charge-warning bulb
  itself. `L` runs a dedicated analog wire through `AD2` pin 17 straight to
  the combination meter's charge-lamp driver `[EWD-K]`. The meter just
  switches a bulb to ground when `L` tells it to. No CAN message is involved
  in illuminating the light.
- **Kouki (LIN-bus "smart charging"):** the alternator has no `S` or `L`
  terminal at all. It exposes only `B` (main output) and a `C` terminal
  carrying a **LIN-bus** signal. That LIN bus also connects a new component
  this platform didn't have before — an **intelligent Battery Sensor**
  (`A78`), an in-line current/voltage/temperature sensor crimped into the
  battery cable near the fusible link block (see the diagram below) — and both
  report into the ECM over LIN, at ECM connector `A` pins 21 (`LIN`) and 2
  (`BATT`) `[EWD-K]`. The ECM uses that data to command the alternator's
  field duty cycle over the same LIN bus (reducing load during acceleration,
  increasing it during coast/braking — standard behavior for this class of
  "smart charging" system, though the LIN message contents themselves are
  firmware internals the EWD doesn't document). The ECM then reports charge
  status to the combination meter purely as a **CAN message**, over the same
  `CANH`/`CANL` pair that already crosses `AD2` at pins 21 and 39 in _both_
  model years `[EWD-K]`. The meter's own CPU decides whether to light the
  charge LED based on that message — there is no dedicated analog wire for it
  to switch anymore.

<figure>
  <img src="/kb/subaru-fa20d-kouki-engine-swap-into-zenki-zc6-zn6/kouki-battery-sensor-location.png" alt="Subaru kouki factory engine-compartment parts-location diagram, showing the A78 Battery Sensor called out near the fusible link block assembly at the battery cable" />
  <figcaption>
    Figure 7: The kouki Battery Sensor (<code>A78</code>), called out next to
    the fusible link block assembly (<code>A75</code>/<code>A76</code>) where
    it's crimped into the battery cable. <code>2018 Subaru BRZ Electrical
    Wiring.pdf</code>, page 39 `[EWD-K]`.
  </figcaption>
</figure>

**Why nothing needs to change on the body harness:** `AD2` pins 21/39 already
carry CAN in a zenki car too, so no new wiring is needed to _deliver_ a
charge-status message. What's gone is the thing the zenki meter actually
listens to: its charge lamp is wired to switch off the analog `AD2` pin 17
signal, not off a CAN message, and the kouki engine/alternator has no wire to
put on that pin — the zenki cluster was simply never built to read a charge
message off CAN.

⚠️ Warning: **Nothing here stops the alternator from charging the battery.**
`B` terminal output and voltage regulation never routed through `AD2` pin 17
or the combination meter — that pin only ever drove the dash bulb. A real
charging fault (dead diode pack, slipped belt, failed field circuit) would
surface as a dead battery or a stall instead of a lit idiot light giving
advance notice, light wired up or not.

**Optional fix:** harvest the donor's Battery Sensor (`A78`) along with the
engine harness if there's any intent to let the kouki ECM manage charging at
all, and plan on an aftermarket charge-light or voltmeter solution (fed from
the `B` terminal directly, or from a standalone ECU output) rather than
expecting the factory dash light to work. Under [Phase 2, Option B](#phase-2)
(standalone ECU), the factory ECM's LIN charging logic doesn't run either
way — **the kouki alternator self-regulates and charges normally with
nothing connected to `C` at all**, confirmed by Andy at AS Motorsports
`[PC]`. No bench test or fallback plan is needed on this point: leaving `C`
unconnected is a supported, working configuration, not a gamble.

</details>

(5.4) Reconnect the crankshaft position sensor. **No splicing is needed
here, and no new 5 V wire needs to be run.**

<details>
  <summary>☝️ Advice — Detail on the kouki hall-effect crank sensor</summary>

The kouki sensor is a 3-wire
Hall-effect device (`VCC`/`OUT`/`GND`), not a 2-wire magnetic-pickup device
like zenki's — see the Introduction and the side-by-side comparison below —
but **the kouki Engine Wire already supplies all three wires**, because the
sensor, the harness, and the ECM all came out of the same donor as one
matched assembly per [Phase 1](#phase-1).

The third wire is not something
the installer adds; it's something the donor harness already has. Use the
late-model sensor with the late-model harness, as a set, exactly as this
document already instructs, and there is nothing to adapt at this
connector.

<figure>
  <img src="/kb/subaru-fa20d-kouki-engine-swap-into-zenki-zc6-zn6/crank-position-sensor-comparison.png" alt="Side-by-side comparison of the zenki and kouki crankshaft position sensor wiring diagrams, showing zenki's 2-wire NE+/NE- differential pair versus kouki's 3-wire VCC/OUT/GND Hall-effect circuit, both routed through the same AC1 connector cavities" />
  <figcaption>
    Figure 8: Zenki's 2-wire differential circuit (page 109) next to kouki's
    3-wire circuit (page 355). Same ECM connector lettering, same <code>AC1</code>
    cavities for the signal/ground pair (3/14) — kouki simply adds a third
    wire on <code>AC1</code> pin 28 for the sensor's 5 V supply <code>[EWD-K]</code>.
  </figcaption>
</figure>

That `AC1` pin 28 isn't a newly-allocated cavity, either — it's the **same
`VC` reference rail that already fed the throttle body's position sensor in
zenki** (zenki page 227, kouki page 114, both ECM pin 19D through `AC1` pin
28 `[EWD-K]` `[RM-Z]`). Kouki's crank sensor is spliced onto a 5 V supply the
harness already carried for another sensor, not fed from a spare pin.

None of this reaches the recipient's body harness — `AC1` is entirely inside
the matched donor engine harness under this document's harvest strategy,
never crossed by the recipient's wiring. The one thing worth stating
plainly: **don't reuse a zenki crank sensor, or a zenki Engine Wire pigtail,
here even if a connector looks compatible.**

The 3-wire kouki sensor and the
2-wire zenki sensor are not interchangeable despite sharing the same `AC1`
footprint — always take the sensor as part of the matched kouki harness, per
[Phase 1](#phase-1), never mixed with zenki parts.

</details>

Reconnect the four
camshaft/VVT sensors, the two knock sensors, and the four oil control
valves, using new O-rings on any sensor that was unseated.

(5.5) Reconnect the DBW throttle body connector and the fuel pressure
sensor/DI fuel rail wiring.

(5.6) Apply dielectric grease to every reconnected connector.

---

<a id="phase-6"></a>

### Phase 6 — Commissioning

(6.1) Fill oil and coolant. Prime the oil system before the first crank if the
engine sat dry for any length of time.

(6.2) **Complete the immobilizer registration chosen in [Phase 2](#phase-2)**
before attempting to start the car.

- **Option A's community-sourced procedure is detailed below — follow it in
  full before the first start attempt.**
- Using recommended Option B, confirm the
  standalone ECU's own security handling (or lack of it).
- Option C's
  registration happens via your dealer/locksmith's SSM4-equivalent tooling.

⚠️ Warning: Do not repeatedly attempt to start the car through immobilizer
failures hoping it resolves itself — resolve the registration first.

#### Option A — Kouki ECU Mated to Zenki Immobilizer via OBD-II `DLC3` Pin-Jump Resync

Install the OEM factory ECM/ECU from the kouki donor.

<figure>
  <img src="/kb/subaru-fa20d-kouki-engine-swap-into-zenki-zc6-zn6/zenki-dlc3-obdii-connector-pinout.png" alt="Subaru zenki factory electrical wiring connector list diagram of the D10 DLC3 OBD-II diagnostic connector, a 16-cavity trapezoidal connector, with cavity 4 and cavity 13 identified as the pins to jumper" />
  <figcaption>
    Figure 9: The <code>D10</code> <code>DLC3</code> connector cavity diagram.
    Cavity <strong>4</strong> (<code>CG</code>, chassis ground) and cavity
    <strong>13</strong> (<code>TC</code>, Terminal Check) are the two cavities
    this procedure jumpers together — confirmed against <code>[RM-Z]</code>'s
    own OBD circuit diagrams, which trace pin 4 to <code>CG</code> (page 140)
    and pin 13 to the ECM's <code>TC</code> line (page 141).
    <code>2013 Subaru BRZ Electrical Wiring.pdf</code>, page 392 `[RM-Z]`.
  </figcaption>
</figure>

<details open>

<summary>⚠️ Warning This procedure is only confirmed same-generation</summary>

No document found reports anyone actually using it across the 2016/2017
(zenki/kouki) boundary, every confirmed success described is one 2012–2016
ECU swapped for another, or one 2017-2020 ECU for another.

The poster who describes the jumper procedure separately states:

> _"the 2017 ecu ROM's/calid is not compatable with 2016 or earlier cars and earlier ecu rom's/calid is not compatable with 2017 cars... you wont get a 2017 car to start on earlier than 2017 rom, and you wont get an early car to work on 2017"_

**Treat the jumper procedure as an unverified lead** for this specific
cross-generation pairing, **have a fallback plan (e.g. Option B) if it doesn't work.**

</details>

⚠️ Warning: **No source consulted for this document specifies a
start-attempt count that triggers a security lockout on this platform.**
Treat the general rule above — don't repeat failed starts hoping it resolves
itself — as the operative limit rather than assuming a specific retry budget
is safe. Stop and re-check the jumper, battery condition, and dwell time
before trying again.

<a id="phase-6-obdii-pin-jump"></a>

OBD-II DLC3 Pin-Jump Resync Procedure

- **Charge the battery first**, and disconnect any switch-mode charger or
  maintainer before starting — reported to introduce electrical noise that
  can disrupt the registration.
- **With the ignition off**, loop a jumper wire across cavity 4 (`CG`) and
  cavity 13 (`TC`) of the `D10` `DLC3` connector — see Figure 9.
  - Keep the door closed and reach through the window to operate the ignition
  - Keep the radio, fans, and lights off to minimize electrical load — opening a door cycles the window and introduces exactly the kind of electrical spike this procedure is trying to avoid `[C]`.
- **With the vehicle in Park/Nutral**
- **Turn the ignition to full ON** (do not press the clutch/do not engine-start/not accessory) with the recipient's own
  working key, or two presses of the Smart Entry fob's start button (in park,
  without pressing the clutch) with the fob left inside the car.
  **Do not attempt to crank or start the engine.**
- **Leave it completely undisturbed for a minimum of 30 minutes.** Do not
  remove the key/fob from the car during this window. The check-engine light
  is reported to flash if the loop is seated on the correct cavities — the
  only confirmation available that the registration/communication mode has
  engaged.
- **Reach through the window and turn the ignition off** without opening the
  door, then remove the jumper and close up the connector.
- Start the car normally and let it idle for **more than 5 seconds** before
  treating the resync as successful `[C]`.

☝️ Advice: **A donor ECU may carry its own aftermarket tuning lock, separate
from the factory immobilizer.** Community guidance for this same procedure
notes that a used ECU previously tuned with a system like EcuTek or BRZEdit
may need to be unlocked with that same tuning tool first — this jumper
procedure resyncs the factory immobilizer pairing, not an aftermarket tune
lock `[C]`.

☝️ Advice: **The recipient's VIN does not need to be written into the ECU for
this procedure to work.** Entering the VIN via Techstream is reported to be
optional — needed only if a dealer or licensing tool checks for it later, not
for the car to start and run `[C]`. The same community source cites this
procedure as appearing in the Toyota/Subaru factory service manual "around
page 4985" `[C]` — well beyond the page range of either factory manual
consulted directly for this document, and not independently verified here.

#### Option B — Bypass Immobilizer with a Standalone ECU

Replace the factory ECM entirely with a plug-in aftermarket standalone ECU that has no immobilizer dependency. Link G5 ECU Plug-In, part `241-4200`.

⚠️ Warning: **`241-4200` is the left-hand-drive part number.** Due to how tight
the factory ECU location is, the LHD and RHD units use different mounting
methods — a right-hand-drive vehicle needs **part `241-4000`** instead `[C]`.

☝️ Advice: **The plug-in hardware and its supplied sample maps target the
zenki-generation engine, not kouki.** A 2017+ donor will not run correctly on
the standard plug-in ECU's out-of-the-box PCLink configuration — the following
settings must be changed before the engine will run `[C]`:

- **Crank trigger.** The kouki `FA20D` uses a Hall-effect crank sensor instead
  of a reluctor, consistent with what this document already notes about the
  generation gap — in PCLink, set **Trigger 1 Type** from `Reluctor` to
  `Optical/Hall`, and set **Trigger 1 Pull-up** to `ON`.
- **DI fuel pressure sensor.** The kouki sensor is a 4-pin unit, not the
  earlier 3-pin part — a change consistent with the fuel-pressure-sensor
  difference already flagged elsewhere in this document. Wire an **8.2 kΩ
  pull-up resistor** between **`C7` (`An Volt 4`)** and 5 V, move the **DI Fuel
  Pressure Source** setting from `An Volt 3` to `An Volt 4`, and recalibrate the
  pressure curve to **0 kPa at 4.06 V** and **30,000 kPa at 0.46 V**.

(6.3) First start: check for leaks, listen for any timing-related knock or
misfire that would indicate a crank/cam sensor or reluctor mismatch, and scan
for stored codes.

(6.4) Confirm the charging system is functioning — a fault in the [Phase 5](#phase-5)
alternator wiring will typically surface quickly as a charge warning or a
battery-voltage code.

---

<a id="post-install"></a>

## Post-installation Checks and Precautions

- Re-torque the engine mount and bellhousing fasteners after the first several
  drive cycles.
- Confirm no stored DTCs related to crank/cam position, knock, or charging
  system after the readiness monitors have had a chance to run.
- Recheck any splice made for the charge-light/voltmeter tap in
  [Phase 5, (5.3)](#phase-5) under load. A marginal connection on a power feed
  tends to show up as a rough idle or a misfire under acceleration rather than
  as an outright dead circuit.

---

<a id="troubleshooting"></a>

## Troubleshooting

This section covers one specific, foreseeable failure scenario this document
creates: reusing the recipient's zenki Engine Room Main Wire with a retained
factory kouki ECM ([Phase 1, (1.3)](#phase-1)) **without** running new wiring
from ECM connector `A` pins 21 (`LIN`) and 2 (`BATT`) out to a Battery Sensor
(`A78`) — see [Phase 5, (5.3)](#phase-5) for the full charging-system trace.
It is not a general diagnostic guide for the swap as a whole; for anything
else, start with the factory manuals' own troubleshooting sections `[RM-Z]`
`[RM-K]`.

**What this scenario actually is:** it's the default outcome of following
[Phase 1, (1.3)](#phase-1)'s advice literally and doing nothing further. A
zenki Engine Room Main Wire has no wiring at those two cavities at all — not
the wrong signal, no signal — because zenki never had a Battery Sensor to
wire up. Skip the extra wiring, and this is where you land.

<details>
  <summary>Symptom: Check Engine Light (MIL) illuminates; charge lamp stays dark</summary>

The charge lamp staying dark is already expected under [Phase 5, (5.3)](#phase-5)
regardless of this scenario �� that's not a new fault. A separately-illuminated
MIL is the thing to pay attention to here.

☝️ Advice: **Likely cause, not a confirmed one.** An ECM built to expect a LIN
device on that bus, finding it permanently silent, is the textbook condition
for a communication-loss DTC on an OBD-II-era vehicle. Treat "probably sets a
code" as a reasonable inference from how LIN/OBD-II systems generally behave,
**not a fact confirmed by either factory manual** — the specific DTC this
would set lives in the repair manual's diagnostic trouble code tables, a
section neither manual consulted for this document was mined for.

- Confirm with a scan tool whether the stored code is a LIN-communication or
  battery-sensor-circuit fault rather than something engine-mechanical —
  don't assume the cause without reading it.
- If it's the LIN fault, this is expected given the wiring choice, not a
  sign anything is broken. The fix is to run the two wires from
  [Phase 5, (5.3)](#phase-5), or to accept a permanently-set code the same
  way (5.3) already accepts a permanently-dark charge lamp.

</details>

<details>
  <summary>Symptom: Battery runs down, or charges erratically, with no warning at all</summary>

With pins 21/2 unwired, the kouki alternator's `C` terminal has nothing to
talk to — not the ECM, not a Battery Sensor, nothing. **This is a supported,
working configuration, not a risk**: the kouki alternator self-regulates and
charges normally with `C` floating, confirmed by Andy at AS Motorsports
`[PC]` — see [Phase 5, (5.3)](#phase-5). No bench test is required on this
point, and this symptom should not occur as a consequence of leaving `C`
disconnected.

If a charging-related symptom shows up anyway (slow cranking, dimming
electronics, a battery that won't hold charge), treat it as a conventional
charging-system fault, not a LIN/Battery Sensor issue: check battery voltage
with the engine running directly at the terminals (don't rely on the dash
for this car, per (5.3)), and inspect the usual suspects — belt tension,
`B` terminal connection, alternator diode pack, battery age/condition —
before suspecting the self-excitation behavior itself.

</details>

---

<a id="references"></a>

## References

- `[RM-Z]` 2012 Subaru BRZ Service Manual Quick Reference Index; 2013 Subaru
  BRZ Engine Mechanical; 2013 Subaru BRZ Electrical Wiring; 2013 Subaru BRZ
  Transmission.
- `[RM-K]` 2017 Subaru BRZ Service Manual `G4440BE`, OCR'd by chapter — cited
  pages 142, 146, 171–172, 808–810, 816–818, 820–821, 839–841, 905–907, 936,
  961–962, 1650, 1654–1655, 2924–2930, 2967–2968.
- `[EWD-K]` 2018 Subaru BRZ Electrical Wiring Diagram `G4450BE` (covers
  MY2017–2020) — cited pages 1–2 (index), 38–49 (wiring routing), 92–93
  (charging), 100–107 (engine control/ECM power), 355 (crankshaft position
  sensor), 418–419 (connector list).
- `[C]` `ft86club.com/forums` — threads on FA20 crankshaft angle sensor type,
  FA20-to-ECU compatibility, engine swaps across model years, immobilizer
  location and pairing, and ECM/cluster mileage cross-checking.
