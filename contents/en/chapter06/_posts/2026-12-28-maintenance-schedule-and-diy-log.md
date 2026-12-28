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

## Real-World Question

Keeping a vehicle reliable past 85,000 km is neither about replacing every part indiscriminately nor waiting for breakdowns. It relies on clean records and smart delegation.

**Question:** When handed a 10-line shop quote, how do you rapidly separate urgent safety items, deferred condition-based monitors, and easy home DIY tasks?

## Real Photos & How It Feels

Sort items by **cost of failure** and **specialized tooling**:

- Low risk, reversible, no lift required (air filters, washer fluid, dry bay care, battery testing, OBD-II logs, tire pressure) → **Home DIY**.
- Safety-critical, hydraulic bleeding, alignments, or fluid-specific transmissions (DOT 3 bleed, unfamiliar EPB swaps, alignments, ATF changes, spark plugs/belts, deep underbody repair) → **Trusted garage / dealer**.

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch06-engine-bay-skyactiv.jpg" alt="Mazda Skyactiv-G engine bay overview" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">Mazda Skyactiv-G engine bay overview for cross-checking routine service items (intake, brake fluid, battery, coolant). (Photo: <a href="https://commons.wikimedia.org/wiki/File:2015_Mazda_MX-5_ND_2.0_SKYACTIV-G_160_i-ELOOP_Motorraum.jpg" target="_blank" rel="noopener">Kickaffe (Mario von Berg) · CC BY-SA 4.0</a>)</figcaption>
</figure>

## Key Parts & How It Works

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

## What to Watch For & DIY Care

Commit updates to [`automotive_lab/maintenance_log_template.csv`]({{ site.baseurl }}/automotive_lab/maintenance_log_template.csv) right inside Git. Whenever a shop proposes duplicate services, verify exact mileage and warranty dates in seconds.

<div class="content-box summary-box" markdown="1">
**Key Takeaways**

- Track 85k–100k km maintenance in structured CSV logs rather than relying on memory.
- Split tasks cleanly between safe **DIY** routines and specialized workshop services.
- Pair 12-week fundamentals with the CX-5 photo baseline to make informed repair decisions.
</div>
