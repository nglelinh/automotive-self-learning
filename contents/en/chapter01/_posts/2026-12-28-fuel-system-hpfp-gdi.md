---
layout: post
title: "Gasoline Direct Injection (GDI) & Denso HPFP"
short_title: "01.2. GDI Fuel & HPFP"
subtitle: "Identifying the camshaft-driven high-pressure fuel pump and observing residual pressure safety"
lesson_order: 2
global_order: 3
week: "Week 3"
duration: "2.5 hrs"
level: "Intermediate"
lang: en
permalink: /en/chapter01/fuel-system-hpfp-gdi/
pair: /vi/chapter01/fuel-system-hpfp-gdi/
chapter: '01'
order: 2
categories:
- chapter01
lesson_type: required
---

## Real-World Question

At the driver-side rear corner of the cylinder head (`fig01`, item 3) sits a silver foam-shrouded pump with a gray electrical connector on top and a green quick-connect hose clip right underneath. At idle, it produces a rhythmic mechanical ticking sound.

**Question:** Where does that ticking come from, and why must you never pop open the green clip just to inspect the hose?

## Real Photos & How It Feels

In a GDI engine, gasoline injects directly into the combustion chamber against high compression pressure. An in-tank low-pressure lift pump (3–4 bar) cannot overcome cylinder pressure or atomize fuel finely enough.

A **camshaft-driven HPFP** (marked `DENSO` on `fig08`) boosts pressure dramatically before feeding the rigid steel fuel rail. The ticking noise comes from its spill-valve solenoid opening and closing with every cam lobe event—normal GDI behavior.

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch01-fuel-rail.jpg" alt="Multi-point gasoline fuel injection rail" style="max-height:460px;width:auto;margin:0 auto;display:block;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">Gasoline fuel injection rail with mounted injectors supplying pressurized fuel to each cylinder. (Photo: <a href="https://commons.wikimedia.org/wiki/File:Multi-point_Gasoline_fuel_injection_rail.jpg" target="_blank" rel="noopener">Flickr user storem · CC BY-SA 2.0</a>)</figcaption>
</figure>

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch01-common-rail-injector.jpg" alt="Bosch high-pressure common rail fuel injector" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">High-pressure fuel injector assembly illustrating the steel body, precision nozzle tip, and electrical solenoid connector. (Photo: <a href="https://commons.wikimedia.org/wiki/File:Bosch_common_rail_injector_(cropped).JPG" target="_blank" rel="noopener">Panoha · CC BY-SA 3.0</a>)</figcaption>
</figure>

## Key Parts & How It Works

**Two-Stage GDI Architecture:**

- **Low-Pressure Supply:** Flexible rubber/nylon line ending in the **green quick-connect clip** (`fig01`, item 4).
- **High-Pressure Pump (HPFP):** Mechanically driven plunger regulated by the gray top solenoid (`fig01`, item 3), feeding rigid metal rail lines and in-chamber injectors.

<div class="content-box note-box" markdown="1">
**Residual Pressure Warning**

- Even after key-off, GDI fuel rails and supply lines stay pressurized enough to atomize fuel violently if cracked open.
- Always follow manufacturer depressurization steps (pulling fuel-pump relay/fuse and running until stall) before servicing fuel fittings. For home inspections, **check visually and by smell only—do not unclip the green connector**.
</div>

## What to Watch For & DIY Care

- Because gasoline no longer sprays onto the backs of intake valves, PCV oil vapor gradually forms carbon deposits around 80,000–120,000 km.
- Preventive habits: use quality RON 95 fuel matching high compression requirements, change oil on schedule to limit crankcase vapor, and inspect intake valves at a qualified shop if cold-start hesitation worsens.

<div class="content-box summary-box" markdown="1">
**Key Takeaways**

- Item 3 in `fig01` is the **Denso GDI High-Pressure Fuel Pump (HPFP)**; rhythmic ticking is normal.
- Never detach the green quick-connect line at home without formal depressurization.
- Consistent oil intervals and clean RON 95 fuel help limit GDI intake deposit buildup.
</div>
