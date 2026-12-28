---
layout: post
title: "85,000–100,000 km Maintenance Schedule & DIY Log"
short_title: "06. 85k+ Schedule & Log"
subtitle: "DIY vs. professional garage matrix, major-milestone checklist, and CSV tracking workflow"
lesson_order: 1
global_order: 11
week: "Week 12"
duration: "2.5 hrs"
level: "Capstone"
lang: en
permalink: /en/chapter06/maintenance-schedule-and-diy-log/
pair: /vi/chapter06/maintenance-schedule-and-diy-log/
chapter: '06'
order: 1
categories:
- chapter06
lesson_type: required
---

<div class="textbook-objectives" markdown="1">
**Learning Objectives**

- Build a prioritized maintenance roadmap covering **85,000–100,000 km**.
- Separate low-risk **DIY tasks** from jobs best delegated to an equipped workshop.
- Track mileage, parts, and baselines cleanly using `automotive_lab/maintenance_log_template.csv`.
</div>

## Opening Problem

Keeping a vehicle reliable past 85,000 km is neither about replacing every part indiscriminately nor waiting for breakdowns. It relies on clean records and smart delegation.

**Question:** When handed a 10-line shop quote, how do you rapidly separate urgent safety items, deferred condition-based monitors, and easy home DIY tasks?

## Intuition and Exploration

Sort items by **cost of failure** and **specialized tooling**:

- Low risk, reversible, no lift required (air filters, washer fluid, dry bay care, battery testing, OBD-II logs, tire pressure) $\to$ **Home DIY**.
- Safety-critical, hydraulic bleeding, alignments, or fluid-specific transmissions (DOT 3 bleed, unfamiliar EPB swaps, alignments, ATF changes, spark plugs/belts, deep underbody repair) $\to$ **Trusted garage / dealer**.

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch06-engine-bay-skyactiv.jpg" alt="Mazda Skyactiv-G engine bay overview" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">Mazda Skyactiv-G engine bay overview for cross-checking routine service items (intake, brake fluid, battery, coolant). (Photo: <a href="https://commons.wikimedia.org/wiki/File:2015_Mazda_MX-5_ND_2.0_SKYACTIV-G_160_i-ELOOP_Motorraum.jpg" target="_blank" rel="noopener">Kickaffe (Mario von Berg) · CC BY-SA 4.0</a>)</figcaption>
</figure>

## Formal Definitions and Main Results

<div class="textbook-definition" markdown="1">
**Table 1 — DIY vs. Workshop Matrix (Mazda CX-5, 85k–100k km)**

| Item | Reference Interval | Owner | Current Vehicle Note |
| :--- | :---: | :---: | :--- |
| Engine oil & filter | 5k–10k km / 6–12 mo | Garage (or lifted DIY) | Bi-weekly dipstick checks |
| Engine & cabin air filters | Check monthly / swap 15k–20k km | **DIY** | Fast, cost-effective |
| MAF sensor (`PE01`) | Clean 10k–20k km | **DIY** | Dedicated `MAF Sensor Cleaner` |
| Varta Q85 EFB battery | Test 6 mo / ~2.5–4 yr life | **DIY monitor** | Fresh install `21-11-26` |
| Rear shock bump stops | Visually check 10k km | Garage swap | Replaced near ~`85,000 km` |
| DOT 3 brake fluid | 2–3 yrs or > 3% moisture | Garage flush | Check level & clarity (`fig01`) |
| Iridium plugs & drive belt | Inspect 80k–100k km | Garage | Confirm history in records |
| Automatic transmission fluid | Consider check/drain 60k–100k km | Specialist | Specify Mazda ATF FZ |
| Coolant (FL22) | Monitor reservoir; major swap | Garage | Verify manual interval |
| Dry bay & 40° underbody rinse | Every 3–6 mo | **DIY** | Follow Labs 1 & 2 |
</div>

## Worked Examples and Computation

<div class="textbook-example" markdown="1">
**Example 1 (Planning the 100,000 km Milestone):** At $15000\ \text{km/year}$ starting from `85,200 km` in late Dec 2026, when do you reach `100,000 km` and the two-year battery CCA check after `21-11-26`?

**Solution:**

$$
\Delta s = 100000 - 85200 = 14800\ \text{km} \implies t \approx \frac{14800}{15000} \approx 0.99\ \text{yr}
$$

Plan the major `100,000 km` inspection around **December 2027**, and schedule a thorough CCA battery test around **November 2028**.
</div>

## Applications

Commit updates to [`automotive_lab/maintenance_log_template.csv`]({{ site.baseurl }}/automotive_lab/maintenance_log_template.csv) right inside Git. Whenever a shop proposes duplicate services, verify exact mileage and warranty dates in seconds.

## Exercises and Extensions

### Tier 1: Computational
At `18,000 km/year`, how many months remain from `85,200 km` to `100,000 km`?

<details markdown="1">
<summary>Show answer</summary>
At $1500\ \text{km/month}$, $14800 / 1500 \approx 9.9$ months.
</details>

### Tier 2: Conceptual
List the three minimum required fields for every maintenance CSV entry.

<details markdown="1">
<summary>Show answer</summary>
Date (`date`), odometer (`odometer_km`), and specific action/part (`action_done`, `parts_or_fluid`).
</details>

### Tier 3: Analytical & Proofs
Why is exact OEM fluid specification (e.g., Mazda ATF FZ) even more critical for automatic transmissions than picking a near-match motor oil?

<details markdown="1">
<summary>Show answer</summary>
ATF doubles as a hydraulic control fluid and friction modifier for wet clutch packs; mismatched friction/viscosity characteristics can cause harsh shifts, clutch slip, or solenoid wear.
</details>

### Tier 4: Comparative & Critical Thinking
Contrast condition-based monitoring on a mildly torn plastic wheel-arch liner vs. preventive replacement on a deeply cracked serpentine belt.

<details markdown="1">
<summary>Show answer</summary>
A minor liner tear has low failure cost and can be monitored or deferred; a snapped serpentine belt disables charging and belt-driven cooling immediately, justifying preventive replacement.
</details>

### Tier 5: Exploratory
Append your latest oil change, tire status, and Week 6 OBD-II baseline into `automotive_lab/maintenance_log_template.csv` and commit it.

<div class="content-box summary-box textbook-block" markdown="1">
**Summary**

- Track 85k–100k km maintenance in structured CSV logs rather than relying on memory.
- Split tasks cleanly between safe **DIY** routines and specialized workshop services.
- Pair 12-week fundamentals with the CX-5 photo baseline to make informed repair decisions.
</div>
