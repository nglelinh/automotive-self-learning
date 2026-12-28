---
layout: post
title: "Garage Safety, DIY Tools & 12-Week Study Plan"
short_title: "00. Safety & 12-Week Plan"
subtitle: "Establishing safe lifting, thermal, chemical, and electrical protocols before working on a car"
lesson_order: 1
global_order: 1
week: "Week 1"
duration: "3 hrs"
level: "Foundation"
lang: en
permalink: /en/chapter00/safety-tools-and-study-plan/
pair: /vi/chapter00/safety-tools-and-study-plan/
chapter: '00'
order: 1
categories:
- chapter00
lesson_type: required
---

<div class="textbook-objectives" markdown="1">
**Learning Objectives**

- Identify the four primary DIY garage hazards: mechanical (jack collapse), thermal (scalding coolant/exhaust), chemical (brake fluid/high-pressure fuel), and electrical (12V short circuits).
- Organize existing roadside gear (portable inflator, scissor jack, flashlight, warning triangle, heavy-duty cable ties) alongside staged tool upgrades.
- Navigate the bilingual 7-chapter curriculum and the two photo-based Mazda CX-5 inspection labs.
</div>

## Opening Problem

You plan to crawl briefly underneath your SUV over the weekend to inspect the rubber exhaust hanger and surface oxidation on the rear exhaust flange. The car is parked on a slightly sloped garage floor, and you have the factory scissor jack in the trunk.

**Question:** Is it safe to lift one corner on the factory scissor jack and slide underneath for a five-minute look? What mechanical failure mode makes that shortcut dangerous?

## Intuition and Exploration

A factory scissor jack is designed for **one purpose only**: roadside tire changes where no part of your body enters under the vehicle. Its narrow footprint and slender lead screw handle vertical lifting well, yet offer minimal lateral stability on sloped or slick surfaces.

**Jack stands**, by contrast, distribute load through a wide triangulated base and lock mechanically on solid steel pins. Remember the universal garage rule: **jacks lift, jack stands hold**.

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch00-jack-stand.jpg" alt="Metal jack stand supporting a vehicle beside its wheel" style="max-height:460px;width:auto;margin:0 auto;display:block;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">A metal jack stand supporting a vehicle on a flat paved surface — always pair a jack with jack stands before going underneath. (Photo: <a href="https://commons.wikimedia.org/wiki/File:Car_jack_stand_supports_the_side_of_a_cream-colored_vehicle_above_a_paved_surface.jpg" target="_blank" rel="noopener">Shixart1985 · CC BY 2.0</a>)</figcaption>
</figure>

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch00-torque-wrench.jpg" alt="Click torque wrench 20-220 Nm with socket" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">A click-type torque wrench (20–220 Nm) ensures wheel lug nuts and fasteners are tightened to manufacturer specification. (Photo: <a href="https://commons.wikimedia.org/wiki/File:Torque_wrench_20-220_Nm.jpg" target="_blank" rel="noopener">Lead holder · CC BY-SA 4.0</a>)</figcaption>
</figure>

## Formal Definitions and Main Results

<div class="textbook-definition" markdown="1">
**Definition 1 (Safety Triad):** Every under-hood or under-vehicle session requires three simultaneous states:

1. **Mechanical stability:** Shift to `P`, engage the electronic parking brake (`EPB`), chock opposite wheels, and support the vehicle on rated jack stands before inspecting underneath.
2. **Cool & depressurized:** Let the engine sit off for 45–60 minutes before touching the radiator cap, exhaust manifold, or muffler. Never disconnect GDI fuel lines without proper depressurization.
3. **Electrical isolation:** Disconnect the negative (`-`) battery terminal first whenever servicing wiring, throttle bodies, or airbag-adjacent circuits.
</div>

<div class="textbook-safety" markdown="1">
**Chemical & Waste Handling**

- **DOT 3 brake fluid** is strongly hygroscopic and strips automotive paint quickly; rinse spills immediately with plenty of clean water.
- **Used motor oil and coolant** must be sealed in labeled containers and dropped off at certified recycling points or service centers.
- **Brake dust and exhaust soot** contain fine particulates; wear safety glasses and a mask when brushing oxidation or blowing dust.
</div>

## Worked Examples and Computation

<div class="textbook-example" markdown="1">
**Example 1 (Static load per jack stand):** A compact crossover with curb mass $m = 1550\ \text{kg}$ has a $60\% / 40\%$ front/rear weight distribution. Estimate the load per front jack stand and specify a sensible pair rating.

**Solution:**

Total vehicle weight:

$$
W = m g = 1550 \times 9.81 \approx 15206\ \text{N}
$$

Front axle share ($60\%$):

$$
W_{\text{front}} = 0.60 \times 15206 \approx 9123\ \text{N} \implies m_{\text{front}} \approx 930\ \text{kg}
$$

Each front stand carries roughly $465\ \text{kg}$ statically. Using a safety factor $k_s \ge 3$ to cover dynamic wrenching forces, choose a pair rated at **2–3 tons** minimum.
</div>

## Applications

| Stage | Recommended Additions | Course Use |
| :--- | :--- | :--- |
| **Basic (Weeks 1–4)** | Nitrile gloves, safety glasses, microfiber towels, soft detailing brushes, water-based engine cleaner | Fluid checks, air filter dusting, dry engine cleaning |
| **Intermediate (Weeks 5–9)** | Digital multimeter, quality ELM327/OBD-II adapter, `MAF Sensor Cleaner`, wheel chocks | EFB battery checks, live `STFT/LTFT` logging, MAF care |
| **Underbody (Weeks 10–12)** | 3-ton jack stands, hydraulic floor jack, metric sockets (8–19 mm), torque wrench, 600 °C heat-resistant paint | Safe underbody inspection, exhaust flange treatment |

## Exercises and Extensions

### Tier 1: Computational
Calculate the approximate static mass supported by each rear jack stand for $m = 1550\ \text{kg}$ with a $40\%$ rear distribution.

<details markdown="1">
<summary>Show answer</summary>
$m_{\text{rear}} = 0.40 \times 1550 = 620\ \text{kg}$, so each rear stand supports roughly $310\ \text{kg}$ ($\approx 3041\ \text{N}$).
</details>

### Tier 2: Conceptual
Why must the **negative (`-`) battery clamp** be removed first and reconnected last?

<details markdown="1">
<summary>Show answer</summary>
The chassis metal is tied to ground (negative). If a wrench touches the positive terminal while the negative clamp is attached, accidental contact with any bracket creates a direct short circuit. Removing negative first isolates the entire chassis.
</details>

### Tier 3: Analytical & Proofs
Explain why a pressurized hot radiator cap can cause instant boiling spray the moment it is twisted open, even if the temperature gauge appears normal.

<details markdown="1">
<summary>Show answer</summary>
Boiling point rises with pressure. Under roughly $0.9$–$1.1\ \text{bar}$ gauge pressure, coolant stays liquid around $105$–$115\,^\circ\text{C}$. Opening the cap abruptly drops pressure to $1\ \text{atm}$, leaving the coolant superheated and triggering violent flash boiling.
</details>

### Tier 4: Comparative & Critical Thinking
Compare high-pressure engine bay washing vs. dry brush + mild cleaner + damp microfiber wiping. When, if ever, is rinsing justified?

<details markdown="1">
<summary>Show answer</summary>
Dry/damp cleaning minimizes moisture intrusion into connectors, ignition coils, fuse boxes, PCM/ECU, and the MAF sensor, making it ideal for lightly dusty bays. Low-pressure fan rinsing is reserved strictly for heavy mud or grease accumulation after masking all sensitive electronics.
</details>

### Tier 5: Exploratory
Audit your current trunk emergency kit and list the three highest-value maintenance tasks you want to master over the next 12 weeks.

<div class="content-box summary-box textbook-block" markdown="1">
**Summary**

- Enforce the triad: **solid support, cool/depressurized systems, electrical isolation**.
- Progress sequentially through 7 chapters over 12 weeks (3–4 hrs/week) combining engineering fundamentals with CX-5 photo labs.
- Purchase tools incrementally as each module requires them.
</div>
