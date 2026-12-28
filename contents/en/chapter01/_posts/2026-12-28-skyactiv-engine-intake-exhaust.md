---
layout: post
title: "Skyactiv-G Engine, Air Intake Path & Exhaust System"
short_title: "01.1. Skyactiv-G & Intake–Exhaust"
subtitle: "From the ideal Otto cycle and high compression ratios to MAF metering and throttle control"
lesson_order: 1
global_order: 2
week: "Week 2"
duration: "3 hrs"
level: "Beginner – Intermediate"
lang: en
permalink: /en/chapter01/skyactiv-engine-intake-exhaust/
pair: /vi/chapter01/skyactiv-engine-intake-exhaust/
chapter: '01'
order: 1
categories:
- chapter01
lesson_type: required
---

<div class="textbook-objectives" markdown="1">
**Learning Objectives**

- Relate compression ratio $r$ and ideal Otto efficiency $\eta_{\text{Otto}}$ to the naturally aspirated Skyactiv-G architecture.
- Trace the exact intake airflow path: airbox $\to$ `PE01` MAF sensor $\to$ corrugated intake duct $\to$ electronic throttle body $\to$ 4-runner manifold.
- Describe the roles of the four ignition coils, oxygen sensors, exhaust heat shield, and rear muffler.
</div>

## Opening Problem

Tracing the intake path on the driver side of a Mazda CX-5, fresh air enters a square plastic airbox, passes a two-screw sensor (`PE01`), travels through a flexible corrugated rubber bellows, and reaches the throttle body.

**Question:** Why does a tiny tear in the rubber duct *downstream* of the MAF sensor trigger rough idling and lean codes, whereas a crack *upstream* of the MAF sensor is usually much less noticeable?

## Intuition and Exploration

The engine computer (`PCM/ECU`) targets a stoichiometric air–fuel mass ratio near $14.7:1$ for standard gasoline. The **MAF (Mass Air Flow)** sensor is the single scale weighing incoming air mass per second ($\dot{m}_{\text{air}}$ in g/s).

- A leak **upstream** of the MAF still passes through the sensor before entering the cylinders (it mainly lets unfiltered dust in).
- A leak **downstream** of the MAF introduces *unmeasured air* (vacuum leak). The ECU injects fuel only for the weighed air, resulting in a lean mixture, rough idle, elevated positive `STFT/LTFT`, and potentially fault code `P0171`.

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch01-skyactiv-engine.jpg" alt="Mazda Skyactiv-G 2.5L engine" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">Mazda Skyactiv-G 2.5L gasoline engine showing the intake side, cylinder head, and accessory drive. (Photo: <a href="https://commons.wikimedia.org/wiki/File:Geneva_MotorShow_2013_-_Mazda_Skyactiv-G2.5L_engine.jpg" target="_blank" rel="noopener">Clément Bucco-Lechat · CC BY-SA 3.0</a>)</figcaption>
</figure>

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch01-throttle-body.jpg" alt="Automotive throttle body" style="max-height:460px;width:auto;margin:0 auto;display:block;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">Automotive throttle body regulating intake airflow into the manifold under ECU and accelerator pedal control. (Photo: <a href="https://commons.wikimedia.org/wiki/File:Throttle_Body.jpg" target="_blank" rel="noopener">Musay16 · CC BY-SA 4.0</a>)</figcaption>
</figure>

## Formal Definitions and Main Results

<div class="textbook-theorem" markdown="1">
**Result 1 (Ideal Otto Cycle Efficiency):** Given compression ratio $r = V_{\max}/V_{\min}$ and specific heat ratio $\gamma \approx 1.4$ for air:

$$
\eta_{\text{Otto}} = 1 - \frac{1}{r^{\gamma - 1}}
$$

Higher $r$ extracts more mechanical work per unit of fuel heat, while increasing knock sensitivity unless residual exhaust gas heat is scavenged effectively.
</div>

<div class="textbook-definition" markdown="1">
**Definition 1 (CX-5 Intake & Ignition Assemblies):**

- **Air Filter Box:** Pleated paper element accessible via two spring clips.
- **MAF Sensor (`PE01`):** Hot-wire/film mass flow sensor; sensitive to oil mist and dust contamination.
- **Corrugated Intake Bellows:** Absorbs engine rock on hydraulic mounts without cracking the rigid airbox.
- **Electronic Throttle Body:** Regulates airflow angle via stepper/DC motor driven by PCM commands.
- **4-Runner Manifold & 4 Ignition Coils:** Distribute metered air and deliver high-voltage sparks independently to each cylinder.
</div>

## Worked Examples and Computation

<div class="textbook-example" markdown="1">
**Example 1 (Comparing $r = 10$ vs. $r = 13$):** Using $\gamma = 1.4$, compute the theoretical thermal efficiency gain when moving from a conventional gasoline engine ($r = 10$) to a high-compression Skyactiv-G design ($r = 13$).

**Solution:**

$$
\eta_{10} = 1 - \frac{1}{10^{0.4}} \approx 1 - \frac{1}{2.512} \approx 60.2\%
$$

$$
\eta_{13} = 1 - \frac{1}{13^{0.4}} \approx 1 - \frac{1}{2.792} \approx 64.2\%
$$

That represents roughly $+4.0$ percentage points of ideal cycle gain before friction and heat losses.
</div>

## Applications

Refer to [Lab 1 – `fig08` and `fig09`]({{ site.baseurl }}/en/chapter05/lab-cx5-engine-bay-inspection/#fig08):

- Inspect the paper filter monthly; blow dust from the **clean side toward the dirty side**.
- Clean the MAF sensor strictly with dedicated **MAF Sensor Cleaner**—never lubricants or cotton swabs.
- Never force the electronic throttle plate open by hand while the battery negative clamp is connected.

## Exercises and Extensions

### Tier 1: Computational
Compute the ideal Otto thermal efficiency for $r = 14$ with $\gamma = 1.4$.

<details markdown="1">
<summary>Show answer</summary>
$\eta_{14} = 1 - 14^{-0.4} \approx 1 - 0.348 \approx 65.2\%$.
</details>

### Tier 2: Conceptual
What purpose does the crankcase breather hose connected downstream of the MAF serve?

<details markdown="1">
<summary>Show answer</summary>
It routes blow-by oil vapors from the valve cover back into the intake stream to be combusted cleanly, while gradually leaving thin oily residue around the throttle plate over high mileage.
</details>

### Tier 3: Analytical & Proofs
Why do long 4-2-1 exhaust headers combined with a corrugated aluminum firewall heat shield (`fig10`, item 7) complement a high compression ratio?

<details markdown="1">
<summary>Show answer</summary>
Longer separate runners reduce exhaust pressure wave interference from neighboring cylinders, lowering hot residual gas trapped in the chamber and reducing knock risk. The dimpled aluminum shield blocks radiant heat from migrating toward the firewall and rubber hoses.
</details>

### Tier 4: Comparative & Critical Thinking
Compare OEM dry paper air filters with reusable oiled cotton performance filters for daily urban driving.

<details markdown="1">
<summary>Show answer</summary>
Oiled filters reduce slight restriction at wide-open throttle, yet over-oiling deposits oil film onto the MAF sensing wire, skewing readings. For long-term daily reliability and sensor health, dry OEM paper filters remain the consistent choice.
</details>

### Tier 5: Exploratory
With the engine cold, physically trace the full intake duct from front scoop to intake manifold and inspect every corrugated fold for hairline cracking.

<div class="content-box summary-box textbook-block" markdown="1">
**Summary**

- High compression raises $\eta_{\text{Otto}}$; scavenged exhaust headers and heat shielding help manage thermal load and knock.
- Unmetered air entering downstream of the MAF corrupts fuel metering.
- Clean OEM paper filters and proper MAF-safe solvents protect sensor accuracy long-term.
</div>
