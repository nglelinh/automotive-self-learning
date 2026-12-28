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

## Real-World Question

At every traffic light, i-Stop shuts off the engine while A/C blowers, LED headlamps, screens, and ECUs stay powered exclusively by the 12V battery before cranking the engine back to life moments later.

**Question:** If you install an ordinary starter battery matching the same physical tray size instead of an **EFB Q85**, it starts fine on day one—what degrades over the next several months?

## Real Photos & How It Feels

Standard SLI batteries excel at high burst current for 1–2 seconds followed immediately by recharging; they shed active plate material rapidly under repetitive partial discharge (micro-cycling).

**EFB designs (such as the Varta Silver Dynamic EFB Q85 / 115D23L 70Ah)** use thicker plates and polyester scrim separators to survive repeated start-stop cycling. A **battery current sensor** on the negative clamp reports real-time State of Charge (`SOC`) to enable or inhibit i-Stop.

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch03-battery-check.jpg" alt="Mechanic checking 12V car battery voltage" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">Checking a 12V car battery with a multimeter to assess state of charge (SOC) and alternator charging health. (Photo: <a href="https://commons.wikimedia.org/wiki/File:Auto_mechanic_checking_old_car_battery_voltage.jpg" target="_blank" rel="noopener">Shixart1985 · CC BY 2.0</a>)</figcaption>
</figure>

## Key Parts & How It Works

**Multimeter 12V Diagnostic Table:**

| Test State (Reference) | DC Voltage | Technical Interpretation |
| :--- | :---: | :--- |
| Overnight rest (≥ 8 hrs off) | ≈ 12.6–12.7 V | Fully charged (SOC ≈ 100%) |
| Overnight rest | ≈ 12.2–12.4 V | Partial charge; monitor or top-up charge |
| Overnight rest | < 12.0 V | Weak or deeply discharged |
| Cranking minimum | ≥ 9.6 V (healthy > 10.2 V) | Solid crank; < 9.6 V warrants CCA load test |
| Running with headlights/A/C on | ≈ 13.5–14.5 V | Alternator charging normally |

## What to Watch For & DIY Care

Refer to [Lab 1 – `fig05`]({{ site.baseurl }}/en/chapter05/lab-cx5-engine-bay-inspection/#fig05):

- Note the handwritten install date `21-11-26` (Nov 21, 2026) on the Varta Silver Dynamic EFB Q85 casing for tracking its 2.5–4 year service window.
- Follow Mazda `i-Stop` initialization / `BATT_DAY` reset steps after installing a fresh battery so the PCM learns accurate SOC capacity.
- Check the fuse-box diagram printed under the lid (`fig05`, item 3) and always match exact amp ratings.

<div class="content-box summary-box" markdown="1">
**Key Takeaways**

- i-Stop vehicles require **EFB chemistry** (e.g., Varta Q85 70Ah) for cyclic durability.
- Resting voltage alone is insufficient; pair it with cranking-dip and periodic CCA checks after 2 years.
- Keep battery tops dry, clamps tight, and fuse covers latched during semiannual inspections.
</div>
