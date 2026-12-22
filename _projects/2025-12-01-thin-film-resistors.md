---
layout: project
title: Designing and Fabricating Thin-Film Aluminum Resistors
description: A three-lab sequence in my Introduction to Nanoscience and Nanoengineering course, where I designed a photolithography mask and fabricated aluminum thin-film resistors on a silicon chip.
technologies:
  - Photolithography
  - Thin-film deposition
  - IntelliSuite
  - GIMP
  - Microscopy
featured: false
image: /assets/images/nano-hero.png
imagealt: Black-and-white photolithography mask with four straight aluminum resistors and one resistor shaped around a Cornell bear logo
---

## Overview

In my Introduction to Nanoscience and Nanoengineering course at Cornell, three lab sessions built toward one goal: designing and making my own thin-film aluminum resistors. I calculated the resistor dimensions, designed the photolithography mask, watched the aluminum film being deposited, patterned the chip myself, and then measured the finished resistors and compared them with my predictions.

## Lab 2: Simulation and resistor design

The sequence started with a demonstration of IntelliSuite, software used to simulate how a microelectromechanical (MEMS) device is made and how it behaves. We modeled a comb drive, in which a voltage between a fixed comb and a movable comb creates an electrostatic force that moves the movable comb. Walking through the mask layout, process simulation, and electrostatic and mechanical analysis showed how much computer modeling can save in cost and time before anything is made in a cleanroom.

I then used the resistance equation, R = ρL/A, to choose the dimensions of four aluminum resistors: 20 Ω and 40 Ω versions at widths of 100 µm and 200 µm. Pairs of resistors with a 1:2 resistance ratio form voltage dividers that cut the input voltage to one third.

<img src="{{ site.baseurl }}/assets/images/nano-process.webp" alt="Hand-drawn cross-sections of the wafer for positive and negative photoresist: after development, after aluminum etching, and after resist removal" width="720" height="470" style="display:block; width:100%; max-width:720px; height:auto; margin:0 auto;">

I also drew how the wafer changes at each step of photolithography, for both positive and negative photoresist: after the resist is developed, after the aluminum is etched, and after the remaining resist is removed.

## Lab 3: Mask design and aluminum deposition

<img src="{{ site.baseurl }}/assets/images/nano-mask.png" alt="Photolithography mask design with four straight resistors of different lengths and a fifth resistor shaped around a Cornell bear logo" width="561" height="640" style="display:block; width:100%; max-width:420px; height:auto; margin:0 auto;">

I designed the mask in GIMP. It holds the four straight resistors from Lab 2 plus a fifth, creative resistor built around a Cornell bear. To predict that resistor's resistance, I split its shape into rectangles and treated them as resistors in series and parallel, which gave an estimate of about 17.7 ± 1.4 Ω.

We also watched aluminum being deposited onto a silicon wafer by thermal evaporation. Aluminum sits in a tungsten boat inside a vacuum chamber; a large current heats the boat until the aluminum evaporates and settles on the wafer. The vacuum keeps the aluminum from hitting gas molecules or forming insulating aluminum oxide. A quartz crystal monitor tracks the film thickness while it grows, and our film came out 50.0 ± 4 nm thick.

## Lab 4: Pattern transfer and testing

In the last lab I patterned the aluminum-coated chip using the etch-back method. I cleaned and primed the chip, spin-coated photoresist at 3000 RPM, baked it, exposed it to UV light through my mask, developed away the exposed resist, etched off the unprotected aluminum, and finally stripped the remaining resist. Then I measured each resistor with a multimeter.

<img src="{{ site.baseurl }}/assets/images/nano-microscope.webp" alt="Two microscope images at 50x: a contact pad and resistor full of holes in the aluminum, and a contact pad with the resistor completely etched away" width="730" height="360" style="display:block; width:100%; max-width:730px; height:auto; margin:0 auto;">

Most of the resistors did not work: the multimeter overloaded on all but one. Under the microscope at 50x, the reason was clear. The aluminum had been over-etched, leaving holes throughout the film (left), and on two resistors the line had been etched away completely, leaving contact pads with nothing attached (right).

The one resistor I could measure read 1.9 kΩ, against an expected 34.6 ± 3.0 Ω from its measured dimensions. Working backward, that gives an effective resistivity about 55 times higher than aluminum's, far more than measurement error can explain and consistent with current having to squeeze around the gaps in the film. Likely causes include thin or uneven photoresist, overexposure or underdevelopment, or poor adhesion that let the etchant reach areas the resist should have protected.

## Reflection

The resistors didn't turn out the way I designed them, but the labs showed me how sensitive microfabrication is. A small problem in resist coverage, exposure or etch time was enough to destroy features that were 100 times larger than the resolution limit of the printing method. Carrying a device from equations to a mask to a finished chip, and then working out why it failed, taught me why every step of the process needs careful control.
