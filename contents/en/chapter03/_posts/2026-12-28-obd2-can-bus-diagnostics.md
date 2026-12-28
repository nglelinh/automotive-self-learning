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

## Real-World Question

To someone familiar with distributed systems and observability, a modern car is simply a real-time network of controllers (`PCM`, `ABS/DSC`, `TCM`, `BCM`) publishing frames over a shared bus. The OBD-II connector beneath the dash is its debug endpoint.

**Question:** When a Check Engine light throws `P0171` (System Too Lean Bank 1), should you immediately replace the oxygen sensor simply because it reported "lean"?

## Real Photos & How It Feels

**Oxygen sensors are messengers, not usually the culprit.** Compare combined **Fuel Trim (`STFT + LTFT`)** at **idle** versus **held at 2500 rpm**:

- **Vacuum leak after MAF:** Strong intake vacuum at idle pulls unmetered air in, pushing trims strongly positive (e.g., +18%); at 2500 rpm, main airflow swamps the leak so trims return near 0%.
- **Weak fuel pump or under-reading MAF:** Higher load demands more fuel/air, so trims stay flat or climb **even higher** at 2500 rpm.

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch03-obd2-connector.jpg" alt="Female OBD-II 16-pin connector in a car" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">16-pin female OBD-II diagnostic link connector (DLC), typically located under the dashboard on the driver's side. (Photo: <a href="https://commons.wikimedia.org/wiki/File:2016-07_ODB-II_connector_01.JPG" target="_blank" rel="noopener">0x010C · CC BY-SA 4.0</a>)</figcaption>
</figure>

## Key Parts & How It Works

**5-Character DTC Format:**

- Char 1: `P` Powertrain, `B` Body, `C` Chassis (ABS/suspension), `U` Network (CAN communication).
- Char 2: `0` SAE/ISO generic; `1` manufacturer-specific.
- Chars 3–5: subsystem group and fault index.

**CAN Differential Signaling:**

High-speed CAN (`500 kbps` typical) reads V_diff = V_CAN\_H - V_CAN\_L. Recessive `1` sits near 2.5 V on both wires (V_diff ≈ 0 V). Dominant `0` drives `CAN_H` ≈ 3.5 V and `CAN_L` ≈ 1.5 V (V_diff ≈ 2.0 V), rejecting common-mode engine-bay EMI.

## What to Watch For & DIY Care

See `automotive_lab/obd2_quick_reference.md` for PID ranges. For Mazda CX-5 diagnostics, pick a reliable **HS/MS-CAN** adapter (avoid cheap unstable clones) if you ever want module-level reads across `ABS/DSC`, `EPB` maintenance mode, or `BCM`.

<div class="content-box summary-box" markdown="1">
**Key Takeaways**

- Differential CAN signaling resists noise across distributed vehicle modules.
- Comparing `STFT + LTFT` at idle vs. 2500 rpm separates intake leaks from fuel-delivery issues.
- Save Freeze Frame snapshots before clearing any codes.
</div>
