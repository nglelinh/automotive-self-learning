---
layout: post
title: "Hydraulic Braking, ABS/DSC Module & Electronic Parking Brake"
short_title: "04.1. Braking, ABS & EPB"
subtitle: "Pascal pressure gain, driver-side reservoir vs. passenger-side ABS unit, and EPB service safety"
lesson_order: 1
global_order: 7
week: "Week 7"
duration: "3 hrs"
level: "Intermediate"
lang: en
permalink: /en/chapter04/braking-hydraulic-abs-epb/
pair: /vi/chapter04/braking-hydraulic-abs-epb/
chapter: '04'
order: 1
categories:
- chapter04
lesson_type: required
---

## Real-World Question

Moderate foot pressure reliably stops a 1.5-ton SUV. Under the hood (`fig10`), the **brake fluid reservoir sits on the driver side**, while the multi-line aluminum **ABS/DSC block sits far across on the passenger side** (`fig07`, item 2).

**Question:** How are those two assemblies linked, and why must you never C-clamp rear caliper pistons back directly on EPB-equipped CX-5 brakes?

## Real Photos & How It Feels

Incompressible brake fluid transmits pressure evenly in every direction (Pascal's law). The master cylinder beneath the driver-side reservoir pushes pressurized fluid through hard steel lines routed along the firewall to the **ABS/DSC modulator** (`fig07`, item 2), which distributes independent modulated channels to all four wheels (`fig02`, item 6; `fig04`, item 4).

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch04-disc-brake.jpg" alt="Car disc brake caliper and rotor" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">Automotive disc brake assembly featuring the rotor, caliper, and brake pads that clamp to decelerate the wheel. (Photo: <a href="https://commons.wikimedia.org/wiki/File:Disk_brake_dsc03682.jpg" target="_blank" rel="noopener">Wikimedia Commons · CC BY-SA 3.0</a>)</figcaption>
</figure>

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch04-abs-hcu.jpg" alt="ABS hydraulic control unit in a car" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">ABS hydraulic control unit (HCU) showing the rigid metal brake lines routed to each wheel cylinder/caliper. (Photo: <a href="https://commons.wikimedia.org/wiki/File:ABS_HCU_April_2018.jpg" target="_blank" rel="noopener">Samf4u · CC BY-SA 4.0</a>)</figcaption>
</figure>

## Key Parts & How It Works

**Pascal Force Amplification:**

For master-cylinder diameter d_1 and caliper piston diameter d_2:

<div class="content-box note-box" markdown="1">
**Rear EPB Caliper Warning**

- Rear calipers (`fig02`, item 6) integrate electric parking-brake motors.
- Always trigger **EPB Maintenance Mode** (pedal/switch sequence or scan tool) before pushing pistons in during pad replacement; forcing them manually breaks internal jack-screw threads.
</div>

## What to Watch For & DIY Care

- Avoid aiming high-pressure spray directly at rear EPB motor connectors or ABS wheel-speed sensors when rinsing wheel wells (`fig02`, `fig04`).
- Visually inspect rubber brake hoses for cracking, blistering, or damp bleeder screws.

<div class="content-box summary-box" markdown="1">
**Key Takeaways**

- Pascal's law scales pedal force into thousands of Newtons at each caliper.
- Driver-side DOT 3 master cylinder links via steel tubing to the passenger-side ABS/DSC block.
- Enter Maintenance Mode before compressing EPB-equipped rear brake pistons.
</div>
