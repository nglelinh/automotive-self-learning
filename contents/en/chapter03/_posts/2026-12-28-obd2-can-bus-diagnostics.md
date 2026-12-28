---
layout: post
title: "OBD-II Diagnostics, CAN Bus & Live Data Analysis"
short_title: "03.2. OBD-II & CAN Bus"
subtitle: "Differential CAN signaling, decoding 5-character DTCs, and diagnosing fuel trims STFT/LTFT"
lesson_order: 2
global_order: 6
week: "Week 6"
duration: "3 hrs"
level: "Intermediate"
lang: en
permalink: /en/chapter03/obd2-can-bus-diagnostics/
pair: /vi/chapter03/obd2-can-bus-diagnostics/
chapter: '03'
order: 2
categories:
- chapter03
lesson_type: required
---

<div class="textbook-objectives" markdown="1">
**Learning Objectives**

- Understand twisted-pair differential CAN Bus signaling (`CAN_H` / `CAN_L`) and the 16-pin OBD-II port.
- Decode 5-character DTC structures (`P0171`, `C0035`, `U0100`).
- Use `STFT`, `LTFT`, `MAF`, and `ECT` live data to isolate root causes before ordering replacement parts.
</div>

## Opening Problem

To someone familiar with distributed systems and observability, a modern car is simply a real-time network of controllers (`PCM`, `ABS/DSC`, `TCM`, `BCM`) publishing frames over a shared bus. The OBD-II connector beneath the dash is its debug endpoint.

**Question:** When a Check Engine light throws `P0171` (System Too Lean Bank 1), should you immediately replace the oxygen sensor simply because it reported "lean"?

## Intuition and Exploration

**Oxygen sensors are messengers, not usually the culprit.** Compare combined **Fuel Trim (`STFT + LTFT`)** at **idle** versus **held at 2500 rpm**:

- **Vacuum leak after MAF:** Strong intake vacuum at idle pulls unmetered air in, pushing trims strongly positive (e.g., $+18\%$); at 2500 rpm, main airflow swamps the leak so trims return near $0\%$.
- **Weak fuel pump or under-reading MAF:** Higher load demands more fuel/air, so trims stay flat or climb **even higher** at 2500 rpm.

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch03-obd2-connector.jpg" alt="Female OBD-II 16-pin connector in a car" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">16-pin female OBD-II diagnostic link connector (DLC), typically located under the dashboard on the driver's side. (Photo: <a href="https://commons.wikimedia.org/wiki/File:2016-07_ODB-II_connector_01.JPG" target="_blank" rel="noopener">0x010C · CC BY-SA 4.0</a>)</figcaption>
</figure>

## Formal Definitions and Main Results

<div class="textbook-definition" markdown="1">
**Definition 1 (5-Character DTC Format):**

- Char 1: `P` Powertrain, `B` Body, `C` Chassis (ABS/suspension), `U` Network (CAN communication).
- Char 2: `0` SAE/ISO generic; `1` manufacturer-specific.
- Chars 3–5: subsystem group and fault index.
</div>

<div class="textbook-definition" markdown="1">
**Definition 2 (CAN Differential Signaling):** High-speed CAN (`500 kbps` typical) reads $V_{\text{diff}} = V_{\text{CAN\_H}} - V_{\text{CAN\_L}}$. Recessive `1` sits near $2.5\ \text{V}$ on both wires ($V_{\text{diff}} \approx 0\ \text{V}$). Dominant `0` drives `CAN_H` $\approx 3.5\ \text{V}$ and `CAN_L` $\approx 1.5\ \text{V}$ ($V_{\text{diff}} \approx 2.0\ \text{V}$), rejecting common-mode engine-bay EMI.
</div>

## Worked Examples and Computation

<div class="textbook-example" markdown="1">
**Example 1 (Decoding Mode 01 PID 0C — RPM):** Suppose the ECU responds with hex bytes `0A F0`. The SAE J1979 scaling formula is:

$$
\text{RPM} = \frac{256 A + B}{4}
$$

**Solution:**

With `A = 0x0A = 10` and `B = 0xF0 = 240`:

$$
\text{RPM} = \frac{256 \times 10 + 240}{4} = \frac{2800}{4} = 700\ \text{rpm}
$$
</div>

## Applications

See `automotive_lab/obd2_quick_reference.md` for PID ranges. For Mazda CX-5 diagnostics, pick a reliable **HS/MS-CAN** adapter (avoid cheap unstable clones) if you ever want module-level reads across `ABS/DSC`, `EPB` maintenance mode, or `BCM`.

## Exercises and Extensions

### Tier 1: Computational
PID `01 05` (Coolant Temperature) uses $T = A - 40$ (°C). What temperature corresponds to `0x83`?

<details markdown="1">
<summary>Show answer</summary>
`0x83 = 131`, so $T = 131 - 40 = 91\,^\circ\text{C}$.
</details>

### Tier 2: Conceptual
Distinguish **Pending DTC**, **Stored DTC**, and **Freeze Frame**.

<details markdown="1">
<summary>Show answer</summary>
Pending flags a single-trip fault before illuminating the lamp; Stored confirms it after repeated trips; Freeze Frame captures key live metrics at the exact moment the fault tripped.
</details>

### Tier 3: Analytical & Proofs
With the battery disconnected, what resistance should measure across OBD-II pin `6` (`CAN_H`) and pin `14` (`CAN_L`) if two $120\,\Omega$ termination resistors sit in parallel at opposite ends of HS-CAN? What does $120\,\Omega$ indicate?

<details markdown="1">
<summary>Show answer</summary>
$$
R_{\text{eq}} = \frac{120 \times 120}{120 + 120} = 60\,\Omega
$$

Measuring $\approx 120\,\Omega$ indicates an open circuit or disconnected end-node resistor on the bus.
</details>

### Tier 4: Comparative & Critical Thinking
Why is clearing DTCs before capturing Freeze Frame and live-data logs a major diagnostic mistake?

<details markdown="1">
<summary>Show answer</summary>
Clearing codes wipes Freeze Frame evidence, resets `LTFT` adaptation, and clears readiness monitors, forcing dozens of kilometers of driving to reproduce the clue.
</details>

### Tier 5: Exploratory
Capture a warm-idle baseline snapshot (`ECT`, `RPM`, `MAF g/s`, `STFT`, `LTFT`, `Voltage`) and keep it for future drift comparisons.

<div class="content-box summary-box textbook-block" markdown="1">
**Summary**

- Differential CAN signaling resists noise across distributed vehicle modules.
- Comparing `STFT + LTFT` at idle vs. 2500 rpm separates intake leaks from fuel-delivery issues.
- Save Freeze Frame snapshots before clearing any codes.
</div>
