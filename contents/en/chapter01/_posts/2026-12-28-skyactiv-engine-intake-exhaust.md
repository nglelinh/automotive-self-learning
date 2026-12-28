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

## Real-World Question

Tracing the intake path on the driver side of a Mazda CX-5, fresh air enters a square plastic airbox, passes a two-screw sensor (`PE01`), travels through a flexible corrugated rubber bellows, and reaches the throttle body.

**Question:** Why does a tiny tear in the rubber duct *downstream* of the MAF sensor trigger rough idling and lean codes, whereas a crack *upstream* of the MAF sensor is usually much less noticeable?

## Real Photos & How It Feels

The engine computer (`PCM/ECU`) targets a stoichiometric air–fuel mass ratio near 14.7:1 for standard gasoline. The **MAF (Mass Air Flow)** sensor is the single scale weighing incoming air mass per second (\dot{m}_air in g/s).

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

## Key Parts & How It Works

**Why higher compression saves fuel:**

The tighter an engine squeezes the air-fuel mixture before spark ignition, the more pushing force it extracts from each drop of fuel. The trade-off is knock (premature self-ignition) if hot exhaust gas lingers in the cylinder — which is why Skyactiv-G pairs high compression with a 4-2-1 exhaust header to clear hot gases quickly.

**CX-5 Intake & Ignition Assemblies:**

- **Air Filter Box:** Pleated paper element accessible via two spring clips.
- **MAF Sensor (`PE01`):** Hot-wire/film mass flow sensor; sensitive to oil mist and dust contamination.
- **Corrugated Intake Bellows:** Absorbs engine rock on hydraulic mounts without cracking the rigid airbox.
- **Electronic Throttle Body:** Regulates airflow angle via stepper/DC motor driven by PCM commands.
- **4-Runner Manifold & 4 Ignition Coils:** Distribute metered air and deliver high-voltage sparks independently to each cylinder.

## What to Watch For & DIY Care

Refer to [Lab 1 – `fig08` and `fig09`]({{ site.baseurl }}/en/chapter05/lab-cx5-engine-bay-inspection/#fig08):

- Inspect the paper filter monthly; blow dust from the **clean side toward the dirty side**.
- Clean the MAF sensor strictly with dedicated **MAF Sensor Cleaner**—never lubricants or cotton swabs.
- Never force the electronic throttle plate open by hand while the battery negative clamp is connected.

<div class="content-box summary-box" markdown="1">
**Key Takeaways**

- High compression raises \eta_Otto; scavenged exhaust headers and heat shielding help manage thermal load and knock.
- Unmetered air entering downstream of the MAF corrupts fuel metering.
- Clean OEM paper filters and proper MAF-safe solvents protect sensor accuracy long-term.
</div>
