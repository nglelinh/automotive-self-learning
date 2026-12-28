---
layout: post
title: "12V Electrical System, Varta Q85 EFB Battery & i-Stop"
short_title: "03.1. 12V, EFB & i-Stop"
subtitle: "Why start-stop systems demand EFB chemistry, multimeter diagnostics, and alternator verification"
lesson_order: 1
global_order: 5
week: "Week 5"
duration: "3 hrs"
level: "Beginner – Intermediate"
lang: en
permalink: /en/chapter03/battery-charging-and-istop/
pair: /vi/chapter03/battery-charging-and-istop/
chapter: '03'
order: 1
categories:
- chapter03
lesson_type: required
---

<div class="textbook-objectives" markdown="1">
**Learning Objectives**

- Distinguish standard flooded starter batteries (SLI) from Enhanced Flooded Batteries (EFB) used on i-Stop vehicles.
- Measure resting voltage (OCV), cranking dip, and alternator charging voltage using a digital multimeter.
- Locate the Varta Silver Dynamic EFB Q85 (`70Ah`), negative current sensor, fuse box, and PCM/ECU (`fig05`).
</div>

## Opening Problem

At every traffic light, i-Stop shuts off the engine while A/C blowers, LED headlamps, screens, and ECUs stay powered exclusively by the 12V battery before cranking the engine back to life moments later.

**Question:** If you install an ordinary starter battery matching the same physical tray size instead of an **EFB Q85**, it starts fine on day one—what degrades over the next several months?

## Intuition and Exploration

Standard SLI batteries excel at high burst current for 1–2 seconds followed immediately by recharging; they shed active plate material rapidly under repetitive partial discharge (micro-cycling).

**EFB designs (such as the Varta Silver Dynamic EFB Q85 / 115D23L 70Ah)** use thicker plates and polyester scrim separators to survive repeated start-stop cycling. A **battery current sensor** on the negative clamp reports real-time State of Charge (`SOC`) to enable or inhibit i-Stop.

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch03-battery-check.jpg" alt="Mechanic checking 12V car battery voltage" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">Checking a 12V car battery with a multimeter to assess state of charge (SOC) and alternator charging health. (Photo: <a href="https://commons.wikimedia.org/wiki/File:Auto_mechanic_checking_old_car_battery_voltage.jpg" target="_blank" rel="noopener">Shixart1985 · CC BY 2.0</a>)</figcaption>
</figure>

## Formal Definitions and Main Results

<div class="textbook-definition" markdown="1">
**Definition 1 (Multimeter 12V Diagnostic Table):**

| Test State (Reference) | DC Voltage | Technical Interpretation |
| :--- | :---: | :--- |
| Overnight rest ($\ge 8$ hrs off) | $\approx 12.6$–$12.7\ \text{V}$ | Fully charged (SOC $\approx 100\%$) |
| Overnight rest | $\approx 12.2$–$12.4\ \text{V}$ | Partial charge; monitor or top-up charge |
| Overnight rest | $< 12.0\ \text{V}$ | Weak or deeply discharged |
| Cranking minimum | $\ge 9.6\ \text{V}$ (healthy $> 10.2\ \text{V}$) | Solid crank; $< 9.6\ \text{V}$ warrants CCA load test |
| Running with headlights/A/C on | $\approx 13.5$–$14.5\ \text{V}$ | Alternator charging normally |
</div>

## Worked Examples and Computation

<div class="textbook-example" markdown="1">
**Example 1 (Energy consumed during one 60-second i-Stop event):** Assume cabin blowers, lights, and ECUs draw $I = 25\ \text{A}$ at $V = 12.2\ \text{V}$ for $t = 60\ \text{s}$. Compute amp-hours and watt-hours pulled from the 70Ah Varta Q85.

**Solution:**

$$
\Delta Q = I \cdot t = 25\ \text{A} \times \frac{60}{3600}\ \text{h} \approx 0.417\ \text{Ah}
$$

$$
E = V \cdot \Delta Q = 12.2 \times 0.417 \approx 5.08\ \text{Wh}
$$

Each stop takes only $\approx 0.6\%$ of nominal 70Ah, yet dozens of daily cycles plus frequent cranking bursts quickly sulfate non-EFB plates.
</div>

## Applications

Refer to [Lab 1 – `fig05`]({{ site.baseurl }}/en/chapter05/lab-cx5-engine-bay-inspection/#fig05):

- Note the handwritten install date `21-11-26` (Nov 21, 2026) on the Varta Silver Dynamic EFB Q85 casing for tracking its 2.5–4 year service window.
- Follow Mazda `i-Stop` initialization / `BATT_DAY` reset steps after installing a fresh battery so the PCM learns accurate SOC capacity.
- Check the fuse-box diagram printed under the lid (`fig05`, item 3) and always match exact amp ratings.

## Exercises and Extensions

### Tier 1: Computational
If a parking-mode dashcam draws $I = 0.25\ \text{A}$, how many Ah are drained over $24$ hours, and what percentage of a $70\ \text{Ah}$ battery is that?

<details markdown="1">
<summary>Show answer</summary>
$\Delta Q = 0.25 \times 24 = 6.0\ \text{Ah}$ ($\approx 8.6\%$ of nominal capacity per day).
</details>

### Tier 2: Conceptual
Does the optical `S.O.C Indicator` eye monitor all six internal cells or only a single cell?

<details markdown="1">
<summary>Show answer</summary>
It measures electrolyte specific gravity in **one cell only**. A battery can still display green while another cell fails internally—use crank-voltage or CCA testing to confirm overall health.
</details>

### Tier 3: Analytical & Proofs
Why can an aging battery show $12.4\ \text{V}$ resting yet fail to crank strongly?

<details markdown="1">
<summary>Show answer</summary>
Sulfation raises **internal resistance $R_{\text{int}}$**. Under near-zero meter current, terminal voltage stays near open-circuit EMF $E$. Under heavy cranking draw ($I \approx 250$–$400\ \text{A}$), the drop $I \cdot R_{\text{int}}$ collapses terminal voltage below starter/ECU thresholds.
</details>

### Tier 4: Comparative & Critical Thinking
Compare selecting a **Varta Q85 EFB 70Ah** against either a standard non-EFB battery or an under-hood AGM battery.

<details markdown="1">
<summary>Show answer</summary>
Non-EFB batteries wear quickly and trigger i-Stop warnings under start-stop cycling. AGM offers even deeper cycle life but costs more and dislikes elevated engine-bay heat (often mounted in trunks/cabins instead). **EFB Q85** matches OEM thermal and cycling demands best in the CX-5 engine bay.
</details>

### Tier 5: Exploratory
Record three real multimeter readings on your CX-5: morning rest voltage, lowest voltage during push-button start, and steady running charging voltage with A/C on.

<div class="content-box summary-box textbook-block" markdown="1">
**Summary**

- i-Stop vehicles require **EFB chemistry** (e.g., Varta Q85 70Ah) for cyclic durability.
- Resting voltage alone is insufficient; pair it with cranking-dip and periodic CCA checks after 2 years.
- Keep battery tops dry, clamps tight, and fuse covers latched during semiannual inspections.
</div>
