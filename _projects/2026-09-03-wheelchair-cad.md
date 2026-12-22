---
layout: project
title: Wheelchair CAD Model
description: A manual wheelchair modeled in Autodesk Fusion from engineering drawings, for my Cornell DEBUT onboarding assignment.
technologies:
  - Autodesk Fusion
  - CAD
  - Assemblies
  - Engineering drawings
featured: false
image: /assets/images/wheelchair-hero.webp
imagealt: Isometric view of a Fusion model of a manual wheelchair with large spoked rear wheels, caster front wheels, footrests and a curved backrest
---

## Overview

When I joined the research and development team at Cornell DEBUT (Design by Biomedical Undergraduate Teams), my onboarding assignment was to build a complete wheelchair in Autodesk Fusion from a set of engineering drawings provided by the team. The drawing package had five sheets: an assembly drawing of the whole wheelchair, plus part drawings for the frame, the large rear wheel, the caster frame and the caster wheel.

My job was to read each drawing, model every part to its dimensions, and put the parts together into a working assembly that matched the overall drawing.

## The finished assembly

![Full wheelchair assembly in Fusion]({{ site.baseurl }}/assets/images/wheelchair-hero.webp)

The finished model matches the assembly drawing's overall dimensions: 72.75 cm tall, 61.4 cm wide, and 50 cm from the rear axle to the front caster axle. It's made of five components:

- **Frame:** the tubular steel frame, with the seat, the curved backrest, the armrests and the push handles. The frame tubing is 1.6 cm and 2 cm in diameter, and the seat is 42 cm wide.
- **Rear wheels:** two large wheels, each 55.2 cm in diameter, with 12 spokes and an inner rim.
- **Caster frames:** the brackets that hold each front wheel and attach it to the frame.
- **Caster wheels:** two small front wheels.
- **Footrests:** a footrest on each side of the frame.

I modeled each part as its own design and then brought them into one assembly, using joints to locate the parts on the frame. The frame's tubing is built with pipe features, and because the wheelchair is symmetric, I mirrored components from one side to the other instead of modeling both sides. I gave the parts a steel material.

## Rear wheel

<img src="{{ site.baseurl }}/assets/images/wheelchair-rear-wheel-2.jpg" alt="Rear wheel, side view" width="483" height="491" style="display:block; width:100%; max-width:483px; height:auto; margin:0 auto;">

The rear wheel was the most detailed part. Its 12 spokes run from the 8 cm hub out to the rim. Because the spokes repeat evenly around the hub, I used a circular pattern to place them, which kept them evenly spaced and made the part quicker to edit.

## Caster wheel and frame

<img src="{{ site.baseurl }}/assets/images/wheelchair-caster.webp" alt="Caster wheel and caster frame, side view" width="335" height="385" style="display:block; width:100%; max-width:335px; height:auto; margin:0 auto;">

Each front caster combines two drawings: the caster frame, a bracket with a vertical post that fits into the frame, and the small spoked caster wheel that sits inside it on an axle. The caster frame is symmetric, so I modeled one side and mirrored it, and the caster wheel's spokes use a circular pattern like the rear wheel's.
