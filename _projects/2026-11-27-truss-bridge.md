---
layout: project
title: Lightweight Pedestrian Truss Bridge
description: A 12 m aluminum Pratt truss footbridge for an Ithaca gorge, designed for a factor of safety of 2 at minimum weight.
technologies:
  - Statics
  - Truss analysis
  - Euler buckling
  - Unit-load method
featured: true
image: /assets/images/truss-hero.jpg
imagealt: Hand-drawn dimensioned elevation of a 12 m Pratt truss
---

## Executive summary

I designed a lightweight pedestrian bridge to cross a 12 m gorge. The final design uses two **6-panel Pratt trusses, each 2.5 m tall**, made from **6061-T6 aluminum round tubes**. Both trusses together weigh **49.5 kg**. The lowest member factor of safety is **2.27** (top chord, buckling), and the midspan deflection is **16.3 mm**, under the 25 mm limit.

| Requirement | Specification | Final design |
|---|---|---|
| Span | 12 m | 12 m |
| Truss height | 2.0–3.0 m | 2.5 m |
| Bridge width | 2.0 m | 2.0 m |
| Total vertical load | 30 kN | 30 kN |
| Minimum factor of safety | ≥ 2.0 | 2.27 |
| Maximum deflection | ≤ 25 mm | 16.3 mm |
| Structural mass | minimize | 49.5 kg |

**Design objectives:** carry the 30 kN pedestrian load with a factor of safety of at least 2 and no more than 25 mm of deflection, using a planar, pin-jointed, symmetric truss of minimum weight.

## Initial sketches and proposed geometry

I considered three common layouts: Pratt, Howe and Warren. Each used 6 panels of 2 m, so the deck is supported every 2 m. All three have 21 members and 12 joints, so with 3 support reactions each one is rigid and statically determinate.

## Loads

![Load path]({{ site.baseurl }}/assets/images/truss-loads.jpg)

The 30 kN load is shared equally by the two trusses. Each truss carries 15 kN as a uniform load along its 12 m length. I split that load into point loads at the bottom joints, with each joint carrying the deck length halfway to its neighbors (2.50 kN at interior joints, 1.25 kN at the end joints).

## Dimensioned drawing

![Dimensioned drawing]({{ site.baseurl }}/assets/images/truss-dimensioned.jpg)

Joints are labelled A–G along the bottom chord (A is the pin, G is the roller) and H–L along the top chord. Members are numbered 1–21: 1–6 bottom chord, 7–10 top chord, 11 and 21 end posts, 12, 14, 16, 18 and 20 verticals, and 13, 15, 17 and 19 diagonals.

## Free-body diagram

![Free-body diagram]({{ site.baseurl }}/assets/images/truss-fbd.jpg)

Taking moments about the pin at A gives the roller reaction at G, and vertical equilibrium then gives the pin reaction. Because the loads are symmetric, each support carries half of the 15 kN, or 7.5 kN.

## Member-force analysis

![Method of joints]({{ site.baseurl }}/assets/images/truss-joints.jpg)

I used the method of joints, starting at joint A and working toward midspan. Every unknown force was assumed to be in tension, so a negative result means compression. I then checked the midspan top-chord force with the method of sections, taking moments about joint D so that members 3 and 15 drop out of the equation.

![Member forces]({{ site.baseurl }}/assets/images/truss-forces.jpg)

| Members | Force (kN) |
|---|---|
| 1, 2, 5, 6 (bottom chord) | 5.00 T |
| 3, 4 (bottom chord) | 8.00 T |
| 7, 10 (top chord) | 8.00 C |
| 8, 9 (top chord) | 9.00 C |
| 11, 21 (end posts) | 8.00 C |
| 12, 20 (verticals) | 2.50 T |
| 14, 18 (verticals) | 1.25 C |
| 16 (vertical) | 0 |
| 13, 19 (diagonals) | 4.80 T |
| 15, 17 (diagonals) | 1.60 T |

## Material and cross-section selection

![Tube sections]({{ site.baseurl }}/assets/images/truss-sections.jpg)

**Material.** I chose 6061-T6 aluminum. It has about the same yield strength as A36 steel at about one-third of the density.

**Cross-section.** I used round hollow tubes. A tube places material far from its center, which gives a high moment of inertia for its weight, so it resists buckling well in every direction.

**Tension members** are checked against yield: the stress in the member must be no more than half the yield strength. Tension members can't buckle, so this is the only check they need.

**Compression members** are checked against Euler buckling, treating each member as a pin-ended column. The critical buckling load must be at least twice the member force. Buckling capacity falls with the square of the length, so long compression members need much stiffer tubes than short ones.

The governing members are top-chord members 8 and 9 (IJ and JK), which carry the largest compression and reach FS = 2.27 against buckling.

| Group | Members | Tube (mm) | A (mm²) | Max force (kN) | Lowest FS | Governs |
|---|---|---|---|---|---|---|
| Top chord | 7–10 | Ø60.3 × 1.5 | 277 | 9.00 C | 2.27 | Buckling |
| Bottom chord | 1–6 | Ø20 × 1.5 | 87 | 8.00 T | 3.01 | Yield |
| End posts | 11, 21 | Ø88.9 × 1.5 | 412 | 8.00 C | 3.27 | Buckling |
| Verticals | 12, 14, 16, 18, 20 | Ø38 × 1.5 | 172 | 1.25 C | 2.50 | Buckling |
| Diagonals | 13, 15, 17, 19 | Ø20 × 1.5 | 87 | 4.80 T | 5.01 | Yield |

## Vertical deflection (unit-load method)

![Unit load]({{ site.baseurl }}/assets/images/truss-unit-load.jpg)

To find the midspan deflection, I removed the real loads, applied a virtual 1 kN load at joint D, and found the virtual member forces n by the method of joints. By the principle of virtual work, the deflection is the sum over all 21 members of each member's real force times its virtual force times its length, divided by its axial stiffness EA.

| Members | N (kN) | n | L (m) | EA (kN) | Each term (mm) |
|---|---|---|---|---|---|
| 3, 4 | +8.00 | +0.800 | 2.00 | 6,015 | 2.128 |
| 1, 2, 5, 6 | +5.00 | +0.400 | 2.00 | 6,015 | 0.665 |
| 8, 9 | −9.00 | −1.200 | 2.00 | 19,119 | 1.130 |
| 7, 10 | −8.00 | −0.800 | 2.00 | 19,119 | 0.669 |
| 11, 21 | −8.00 | −0.640 | 3.20 | 28,419 | 0.577 |
| 13, 19 | +4.80 | +0.640 | 3.20 | 6,015 | 1.637 |
| 15, 17 | +1.60 | +0.640 | 3.20 | 6,015 | 0.546 |
| 14, 18 | −1.25 | −0.500 | 2.50 | 11,868 | 0.132 |
| 12, 20, 16 | +2.50, 0 | 0 | 2.50 | 11,868 | 0 |

![Deflection table and deflected shape]({{ site.baseurl }}/assets/images/truss-deflection.jpg)

The total midspan deflection is 16.3 mm, within the 25 mm limit. The bottom chord contributes the most (6.9 mm) because its tubes have the smallest area. Members 12, 16 and 20 contribute nothing because they carry no force under the virtual load.

## Total structural mass

![Total mass]({{ site.baseurl }}/assets/images/truss-mass.jpg)

| Group | Count | Total length (m) | Mass per truss (kg) |
|---|---|---|---|
| Top chord (7–10) | 4 | 8.00 | 5.99 |
| Bottom chord (1–6) | 6 | 12.00 | 2.82 |
| End posts (11, 21) | 2 | 6.40 | 7.12 |
| Verticals (12, 14, 16, 18, 20) | 5 | 12.50 | 5.81 |
| Diagonals (13, 15, 17, 19) | 4 | 12.81 | 3.01 |
| **One truss** | 21 | 51.71 | **24.75** |
| **Both trusses** | | | **49.5 kg** |

**Self-weight check.** The members of one truss weigh 0.24 kN, about 1.6% of the 15 kN pedestrian load. Adding this weight at the joints lowers the minimum factor of safety from 2.27 to 2.23 and raises the deflection from 16.3 mm to 16.6 mm. Both still meet the requirements.

## Comparison of design iterations

For each option I chose the lightest tube in each member group that gave FS ≥ 2, then checked the deflection.

| Material | Type | h = 2.0 m | h = 2.5 m | h = 3.0 m |
|---|---|---|---|---|
| A36 steel | Pratt | 101.6 kg / 8.5 mm | 112.4 kg / 6.4 mm | 123.4 kg / 5.1 mm |
| A36 steel | Howe | 126.0 kg / 9.3 mm | 129.9 kg / 8.3 mm | 139.9 kg / 7.1 mm |
| A36 steel | Warren | 113.8 kg / 7.8 mm | 116.1 kg / 6.5 mm | 128.9 kg / 5.2 mm |
| 6061-T6 | **Pratt** | 42.5 kg / 22.5 mm | **47.4 kg / 16.5 mm** | 56.1 kg / 13.1 mm |
| 6061-T6 | Howe | 50.9 kg / 29.7 mm ✕ | 60.0 kg / 22.2 mm | 68.1 kg / 18.5 mm |
| 6061-T6 | Warren | 46.5 kg / 23.7 mm | 50.9 kg / 16.6 mm | 57.9 kg / 12.8 mm |

What I learned from the iterations:
- **The Pratt is lightest every time.** Its long diagonals are in tension and can be thin, and only the short verticals are in compression. A Howe puts its long diagonals in compression, so they need large tubes to resist buckling.
- **Aluminum is about 60% lighter than steel**, but its lower stiffness makes deflection the constraint to watch.
- **I chose h = 2.5 m rather than 2.0 m.** At 2.0 m the truss is about 5 kg lighter but uses 90% of the deflection limit. At 2.5 m it uses about 65%, which leaves margin for joint slip and pedestrian vibration.
- **I chose a larger end post than the lightest option.** The lightest end post at 2.5 m is Ø76.1 mm, with an FS just over 2. I used Ø88.9 mm (FS = 3.27) for extra margin at the supports, which adds about 2 kg.

## Final design and recommendations

**Final design:** Pratt truss, 12 m span, 2.5 m tall, 6061-T6 aluminum round tubes. It weighs **49.5 kg**, has a minimum FS of **2.27** and a midspan deflection of **16.3 mm**.

**Recommendations:**
1. Check the 1.5 mm tube walls for local buckling, especially the large Ø88.9 mm end posts, and consider 2–3 mm walls to make welding easier.
2. Add lateral bracing between the two trusses so the top chords can't buckle sideways, out of the truss plane.
3. Design the deck, floor beams and joint connections, and check pedestrian-induced vibration before construction.
