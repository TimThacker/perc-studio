# ERCOT — Nodal Operating Guide 2.15 (NOGRR282 as approved)

| | |
|---|---|
| **Preset ID** | `ercot_nog_2_15` |
| **Category** | Grid operator standard |
| **Status** | **Adopted (PUCT-approved)**, in force since August 1, 2026 |
| **Primary source** | ERCOT Nodal Operating Guide, Section 2 (December 1, 2026), §2.15 Table A (voltage) and §2.6.4 Table A (frequency) |

## Summary

ERCOT's ride-through requirement for **Large Computational Loads (LCLs)**, as
approved. This preset encodes the rule's two tables, voltage and frequency.

The rule also limits how the facility performs: how fast it recovers, how much
current it draws and how many sags it rides through. **Those are performance
requirements, not model parameters, so this preset does not turn them into CON
values.** They are listed below so that a study can check the facility
against them.

The library also has [ERCOT (NOGRR282)](ercot_nogrr282.md), which carries the
numbers of the November 2025 filing. What changed between the two:

| | Filing, Nov 14, 2025 (`ercot_nogrr282`) | Approved rule (this preset) |
|---|---|---|
| Deepest voltage tier | 0.20 pu, 0.15 s | **0.35 pu**, 0.15 s |
| 1.10-1.20 pu | 2.0 s | **1.0 s** |
| Recovery to ≥90% | 1 s | **2 s**, or 0.5 s after a load transfer |
| Current limit | 125% | **150%**, for at most 0.5 s |
| Frequency table | none encoded | **57.5-63.0 Hz for 299 s** |
| Section | §2.14 | **§2.15** and §2.6.4 |

## Primary source

Read directly from the text of ERCOT's
[Nodal Operating Guide, Section 2](https://www.ercot.com/files/docs/2022/11/01/02-120126.docx)
(December 1, 2026). Both tables and the limits below match the
[PUCT Report on NOGRR282](https://www.ercot.com/files/docs/2026/07/11/282NOGRR-45-PUCT-Report-070926.docx),
which records approval on July 9, 2026 and an effective date of
August 1, 2026. Background is on ERCOT's
[NOGRR282 page](https://www.ercot.com/mktrules/issues/NOGRR282). ERCOT revises
the guide from time to time, so check the current version before a compliance
filing.

## Ride-through envelope

Voltage is the RMS value at the Service Delivery Point, or at the Point of
Interconnection Bus for a load co-located with generation.

### Undervoltage (sag) floor

| Below this voltage (pu) | Must ride through for at least |
|---|---|
| 0.35 | 0.15 s |
| 0.50 | 0.25 s |
| 0.80 | 0.50 s |
| 0.90 | 2.00 s |
| *(continuous from 0.90 pu to 1.10 pu)* | — |

Cooling or mechanical load may trip below 0.35 pu, for any duration.

### Overvoltage (swell) ceiling

| Up to this voltage (pu) | Must tolerate for at least |
|---|---|
| 1.10 | continuous |
| 1.20 | 1.0 s |
| *(above 1.20 pu)* | may ride through or trip |

Until January 1, 2028, a load may also trip or transfer above 1.08 pu if that
lasts 5 s or more and is needed to protect equipment. This allowance is not
encoded.

## Overcurrent limit

**150%** of maximum current in normal operation during an undervoltage
disturbance, for at most 0.5 s. This is a limit on the facility, not the
current limit of its converters, so the preset leaves `IPMAXA` at the app
default of 1.0. With `LFM` = 0.8 in every preset, that lets a block draw at
most 125% of its initial active current, inside the limit. Set `IPMAXA` from
the equipment's data when you have it.

## Post-disturbance recovery requirement

Measured from the moment voltage returns above 0.90 pu:

| Case | Requirement |
|---|---|
| General | ≥90% of pre-disturbance consumption within **2 s** |
| Load-transfer or control-stabilization scheme, sag below 0.80 pu | Begin returning within **0.25 s**, and ≥90% within **0.5 s** |

Related performance requirements in §2.15:

- Between 0.80 and 0.90 pu the load keeps consuming, and may reduce active power
  in proportion to voltage.
- Between 0.50 and 0.80 pu the same applies to loads that satisfy Planning Guide
  §9.5 after January 1, 2028, unless they use a transfer scheme as above.
  Earlier loads do so if capable.
- Below 0.50 pu the load may reduce consumption as needed.
- A load shall not transfer because of a count of sags alone. If its equipment
  makes that unavoidable, it must ride through at least six sags or swells
  within 90 s.

## Reconnection behavior (trip fraction, reconnect fraction, timing)

The rule publishes none of these as settings. All four values are app defaults
that stay inside the limits above.

- **Trip fraction (`FCEASE`)** — **Not standardized.** `FCEASE=1.00` (full
  cease), as in every preset of this library.
- **Reconnect fraction (`FRECON`)** — **Not standardized.** "At least 90%" is a
  checkpoint on the way back, not a fraction that stays off. `FRECON=1.00`.
- **Reconnect delay (`TDRA`/Trecon)** — **Not standardized.** `TDRA=0.0 s`, the
  same default as the SPP preset.
- **Ramp (`RAMPA`/Tramp)** — **Not standardized.** `RAMPA=0.083 s`, this app's
  ramp benchmark (see [the index README](README.md#trip-fraction-reconnect-fraction-and-reconnect-timing-fceasefrecontdrarampa)).

Older presets in this library fill the whole recovery window with `TDRA`. This
one does not: a deadline says what is acceptable, not what the equipment does.
**Enter the facility's own delay and ramp**, then check the result against the
table above. A typical UPS that waits several seconds before it returns does not
meet it.

## Applicability

Large Computational Loads in the ERCOT region. Loads that were operating, or
had completed the agreements and studies listed in §2.15(1), by
November 14, 2025 are exempt, unless they are later modified as described in
§2.15(2).

## Frequency ride-through

From §2.6.4, Table A:

| Frequency (Hz) | Minimum ride-through time |
|---|---|
| above 63.0 | may ride through or trip |
| above 61.2, up to 63.0 | 299 s |
| 58.8 to 61.2 | continuous |
| 57.5, up to 58.8 | 299 s |
| below 57.5 | may ride through or trip |

PERC1 has one frequency trip point per direction, so the block rides through
indefinitely between 58.8 and 61.2 Hz and trips after **299 s** outside that
band (`FUFTP1/TUFTP1 = 58.8 Hz / 299 s`, `FOFTP1/TOFTP1 = 61.2 Hz / 299 s`).
Beyond 57.5 or 63.0 Hz it rides through longer than required, which is always
compliant.

The rule also says consumption should stay within 10% of its pre-disturbance
level during these deviations. See the droop caveat below.

## Plots

### Voltage ride-through

![ERCOT NOG 2.15 voltage ride-through envelope](../figures/envelope_ercot_nog_2_15.svg)

Every exported trip stage is marked - ● undervoltage, ◆ overvoltage; the numbers are stage numbers, grouped where stages share a point.

### Frequency ride-through

![ERCOT NOG 2.15 frequency ride-through](../figures/frequency_ercot_nog_2_15.svg)

The shaded blue band is the block's frequency deadband, with its two trip points (● under-frequency, ◆ over-frequency); red/green shading is the standard's own table where it publishes one.

## How this maps to the exported PERC1 CONs

The four undervoltage rows fill PERC1's four stages exactly (see the
[index README](README.md#how-a-multi-tier-standard-becomes-a-full-multi-stage-psse-con-table)):

| Stage | Voltage (pu) | Duration (s) | CON pair |
|---|---|---|---|
| 1 | 0.90 | 2.00 | `VDPA`/`DMA` |
| 2 | 0.80 | 0.50 | `VDPA1`/`DMA1` |
| 3 | 0.50 | 0.25 | `VDPA2`/`DMA2` |
| 4 | 0.35 | 0.15 | `VDPA3`/`DMA3` |

| Stage | Voltage (pu) | Duration (s) | CON pair |
|---|---|---|---|
| 1 (the 1.10-1.20 pu band) | 1.10 | 1.00 | `VDUA`/`TDUA` |
| 2-4 (above the published tier) | 1.20 | 0.0 | `VDUA1-3`/`TDUA1-3` |

The IT and cooling blocks are identical. The last column says where each value
comes from:

| CON | Value | Source |
|---|---|---|
| `VDPA`-`VDPA3`, `DMA`-`DMA3` | see above | §2.15 Table A |
| `VDUA`-`VDUA3`, `TDUA`-`TDUA3` | see above | §2.15 Table A |
| `FUFTP1`/`TUFTP1`, `FOFTP1`/`TOFTP1` | 58.8 Hz / 299 s, 61.2 Hz / 299 s | §2.6.4 Table A |
| `VRPA` (Vrecon) | 0.90 pu | The voltage at which §2.15 starts the recovery clock |
| `FCEASE` / `FRECON` | 1.00 / 1.00 | App default |
| `TDRA` (Trecon) | 0.0 s | App default |
| `RAMPA` (Tramp) | 0.083 s | App default |
| `NPA` / `NQA` | 0 / 0 (constant power) | App default. 1 follows the proportional reduction the rule permits |
| `IPMAXA` | 1.0 pu | App default |

The PERC1 standard (library) model has one undervoltage point and no
overvoltage or frequency trip. It uses stage 1 only, so it **keeps load
connected for 2 s in deep sags** where the rule requires 0.15 to 0.5 s.

## Known caveats / limitations

- **This is the least the rule requires, not what a facility does.** A block
  that trips exactly at the required time is a boundary case. For a
  facility study, replace the trip stages, reconnect settings and current limit
  with the equipment's own values.
- **Not yet run in PSS/E.** The trip-table mapping is the one validated for
  [ERCOT (NOGRR282)](ercot_nogrr282.md), but these values have only been run in
  the app's own simulator.
- **A load bus that settles at or below 0.90 pu does not reconnect.** The
  model needs the voltage strictly above `VRPA`. See
  [Model behavior and limitations](../model_behavior.md#reconnection-needs-the-voltage-inside-a-window).
- **`DROOPA = 10` (vendor-typical) changes load by 16.7% per Hz**, which is more
  than the rule's 10% once frequency is about 0.6 Hz from nominal. Set droop
  to 0 to hold consumption. See
  [frequency droop](../model_behavior.md#frequency-droop-is-large-and-always-on).
- **The model does not count sags**, so it cannot show compliance with the
  six-in-90-s requirement.
