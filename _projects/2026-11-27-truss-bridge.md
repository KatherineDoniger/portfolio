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
image: /assets/images/truss-dimensioned.jpg
imagealt: Hand-drawn dimensioned elevation of a 12 m Pratt truss
---

<script>
  window.MathJax = { tex: { inlineMath: [['$', '$'], ['\\(', '\\)']] } };
</script>
<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js" async></script>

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

I considered three common layouts: Pratt, Howe and Warren. Each used 6 panels of 2 m, so the deck is supported every 2 m. All three are rigid and statically determinate:

$$m + r = 2j \quad\Rightarrow\quad 21 + 3 = 2(12) = 24\ \checkmark$$

## Loads

![Load path]({{ site.baseurl }}/assets/images/truss-loads.jpg)

The 30 kN load is shared equally by the two trusses. Each bottom joint carries the load on its 2 m tributary length:

$$P_{\text{truss}} = 15\ \text{kN}, \qquad w = \frac{15}{12} = 1.25\ \text{kN/m}$$

$$F_{\text{interior}} = 1.25(2) = 2.50\ \text{kN}, \qquad F_{\text{end}} = 1.25(1) = 1.25\ \text{kN}$$

## Dimensioned drawing

![Dimensioned drawing]({{ site.baseurl }}/assets/images/truss-dimensioned.jpg)

$$\theta = \arctan\frac{2.5}{2.0} = 51.3^\circ, \qquad L_{\text{diagonal}} = \sqrt{2^2 + 2.5^2} = 3.20\ \text{m}$$

## Free-body diagram

![Free-body diagram]({{ site.baseurl }}/assets/images/truss-fbd.jpg)

$$\sum M_A = 0:\ B_y(12) - 2.5(2+4+6+8+10) - 1.25(12) = 0 \ \Rightarrow\ B_y = 7.5\ \text{kN}$$

$$\sum F_y = 0:\ A_y = 7.5\ \text{kN}, \qquad \sum F_x = 0:\ A_x = 0$$

## Member-force analysis

![Method of joints]({{ site.baseurl }}/assets/images/truss-joints.jpg)

I used the method of joints, starting at L0 and working toward midspan. Every unknown force was assumed to be in tension, so a negative result means compression. I then checked the midspan chord with the method of sections:

$$\sum M_{L3}:\ F_{U2U3}(2.5) + 7.5(6) - 1.25(6) - 2.5(4) - 2.5(2) = 0 \ \Rightarrow\ F_{U2U3} = -9.00\ \text{kN (C)}$$

![Member forces]({{ site.baseurl }}/assets/images/truss-forces.jpg)

| Members | Force (kN) |
|---|---|
| L0L1, L1L2, L4L5, L5L6 (bottom chord) | 5.00 T |
| L2L3, L3L4 (bottom chord) | 8.00 T |
| U1U2, U4U5 (top chord) | 8.00 C |
| U2U3, U3U4 (top chord) | 9.00 C |
| L0U1, L6U5 (end posts) | 8.00 C |
| L1U1, L5U5 (verticals) | 2.50 T |
| L2U2, L4U4 (verticals) | 1.25 C |
| L3U3 (vertical) | 0 |
| L2U1, L4U5 (diagonals) | 4.80 T |
| L3U2, L3U4 (diagonals) | 1.60 T |

## Material and cross-section selection

![Tube sections]({{ site.baseurl }}/assets/images/truss-sections.jpg)

**Material.** I chose 6061-T6 aluminum ($E = 69$ GPa, $\sigma_y = 276$ MPa, $\rho = 2700$ kg/m³). It has about the same yield strength as A36 steel at about one-third of the density.

**Cross-section.** I used round hollow tubes. A tube places material far from its center, which gives a high moment of inertia for its weight, so it resists buckling well in every direction.

$$A = \frac{\pi}{4}(D_o^2 - D_i^2), \qquad I = \frac{\pi}{64}(D_o^4 - D_i^4)$$

**Tension members** are checked against yield:

$$FS = \frac{\sigma_y}{N/A} \ge 2$$

**Compression members** are checked against Euler buckling, with $K = 1$ for pinned ends:

$$P_{cr} = \frac{\pi^2 E I}{L^2}, \qquad FS = \frac{P_{cr}}{|N|} \ge 2$$

The governing member is the top chord U2U3:

$$P_{cr} = \frac{\pi^2(69\times10^9)(119.8\times10^{-9})}{2.0^2} = 20.4\ \text{kN}, \qquad FS = \frac{20.4}{9.00} = 2.27\ \checkmark$$

| Mark | Members | Tube (mm) | A (mm²) | Max force (kN) | Lowest FS | Governs |
|---|---|---|---|---|---|---|
| A | Top chord | Ø60.3 × 1.5 | 277 | 9.00 C | 2.27 | Buckling |
| B | Bottom chord | Ø20 × 1.5 | 87 | 8.00 T | 3.01 | Yield |
| C | End posts | Ø88.9 × 1.5 | 412 | 8.00 C | 3.27 | Buckling |
| D | Verticals | Ø38 × 1.5 | 172 | 1.25 C | 2.50 | Buckling |
| E | Diagonals | Ø20 × 1.5 | 87 | 4.80 T | 5.01 | Yield |

## Vertical deflection (unit-load method)

![Unit load]({{ site.baseurl }}/assets/images/truss-unit-load.jpg)

I applied a virtual 1 kN load at midspan joint L3 and found the virtual member forces $n$ by the method of joints. By virtual work:

$$1 \cdot \delta_{L3} = \sum_{k=1}^{21} \frac{N_k\, n_k\, L_k}{A_k\, E}$$

| Members | N (kN) | n | L (m) | EA (kN) | Each term (mm) |
|---|---|---|---|---|---|
| L2L3, L3L4 | +8.00 | +0.800 | 2.00 | 6,015 | 2.128 |
| L0L1, L1L2, L4L5, L5L6 | +5.00 | +0.400 | 2.00 | 6,015 | 0.665 |
| U2U3, U3U4 | −9.00 | −1.200 | 2.00 | 19,119 | 1.130 |
| U1U2, U4U5 | −8.00 | −0.800 | 2.00 | 19,119 | 0.669 |
| L0U1, L6U5 | −8.00 | −0.640 | 3.20 | 28,419 | 0.577 |
| L2U1, L4U5 | +4.80 | +0.640 | 3.20 | 6,015 | 1.637 |
| L3U2, L3U4 | +1.60 | +0.640 | 3.20 | 6,015 | 0.546 |
| L2U2, L4U4 | −1.25 | −0.500 | 2.50 | 11,868 | 0.132 |
| L1U1, L5U5, L3U3 | — | 0 | 2.50 | 11,868 | 0 |

$$\delta_{L3} = 16.3\ \text{mm} \le 25\ \text{mm}\ \checkmark$$

![Deflection table and deflected shape]({{ site.baseurl }}/assets/images/truss-deflection.jpg)

The bottom chord contributes the most deflection (6.9 mm) because its tubes have the smallest area.

## Total structural mass

![Total mass]({{ site.baseurl }}/assets/images/truss-mass.jpg)

$$m = 2\sum_k \rho A_k L_k$$

| Mark | Count | Total length (m) | Mass per truss (kg) |
|---|---|---|---|
| A — top chord | 4 | 8.00 | 5.99 |
| B — bottom chord | 6 | 12.00 | 2.82 |
| C — end posts | 2 | 6.40 | 7.12 |
| D — verticals | 5 | 12.50 | 5.81 |
| E — diagonals | 4 | 12.81 | 3.01 |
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
