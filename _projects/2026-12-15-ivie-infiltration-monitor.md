---
layout: project
title: "IVIE: Wearable IV Infiltration Monitor"
description: A noninvasive sensing patch that watches an IV site for early signs of infiltration, built with Cornell DEBUT. I lead the electrical sub-team, responsible for the sensor circuitry and integration.
technologies:
  - Arduino
  - Circuit design
  - Sensor integration
  - AD5933 bioimpedance
  - PCB design
featured: true
image: /assets/images/ivie-sketch.webp
imagealt: Sketch of the IVIE sensing patch on a forearm next to an IV catheter, with electrodes, strain gauges, thermistors and an LED, wired to an Arduino enclosure
---

## Overview

IVIE is a medical device my team is developing in Cornell DEBUT (Design by Biomedical Undergraduate Teams). It is a noninvasive patch that sits around an IV insertion site and continuously checks for infiltration, when IV fluid leaks into the surrounding tissue instead of the vein.

I lead the electrical sub-team. I'm responsible for the device's circuitry and for integrating its three sensors with the microcontroller, so that every signal reaches the detection software.

## The problem

Infiltration is usually noticed only after swelling or pain appear, and by then it is already too late to prevent damage. Undetected infiltration can cause tissue necrosis, nerve damage, compartment syndrome and permanent loss of limb function.

It is also common. About 1 in 7 peripheral IV catheters has an infiltration or extravasation event, more than 400 million of these catheters are placed in the United States each year, and emergency departments report an incidence of about 25%. That adds up to roughly 55 million potential events a year in the US, across hospitals, infusion centers, oncology and pediatric care.

## Our solution

<img src="{{ site.baseurl }}/assets/images/ivie-sketch.webp" alt="Sketch of the IVIE sensing patch on a forearm next to an IV catheter, wired to an Arduino enclosure" width="900" height="591" style="display:block; width:100%; max-width:900px; height:auto; margin:0 auto;">

The patch combines three sensing methods, chosen from research by a team at the Georgia Institute of Technology that linked them to infiltration in pig models:

- **Temperature:** thermistors track changes in skin temperature at the site.
- **Strain:** strain gauges detect the tissue swelling as fluid builds up.
- **Bioimpedance:** four electrodes measure how the electrical impedance of the tissue changes as extra fluid accumulates.

The sensors are read continuously, and the readings are combined so the device can tell infiltration apart from normal changes in the body. When it detects infiltration, an LED gives an alert. The patch is designed to fit into existing IV workflows.

## Electrical design

<img src="{{ site.baseurl }}/assets/images/ivie-circuit-current.png" alt="Current circuit: strain gauge and thermistor voltage dividers into an Arduino Uno's analog inputs, and an AD5933 impedance board connected over I2C to measure an impedance Z" width="991" height="517" style="display:block; width:100%; max-width:991px; height:auto; margin:0 auto;">

The current circuit is built around an Arduino Uno:

- **Strain gauge:** in a voltage divider with a 200 Ω resistor, read on analog pin A0.
- **Thermistor:** in a voltage divider with a 10 kΩ resistor, read on analog pin A1.
- **Bioimpedance:** an AD5933 impedance board, powered from the Arduino and connected over I2C (SDA and SCL), drives a signal through the tissue and measures its impedance.

<img src="{{ site.baseurl }}/assets/images/ivie-circuit-future.png" alt="Planned circuit: the same design with a drive amplifier buffering the AD5933 output and a receive amplifier reading the current through the tissue" width="983" height="512" style="display:block; width:100%; max-width:983px; height:auto; margin:0 auto;">

The next version adds two amplifiers to the impedance measurement: one buffers the AD5933's output signal before it drives the tissue, and the other reads the current that comes back through it.

### PCB development

To make IVIE small enough to wear, we are designing a custom PCB that combines the Arduino, the strain gauge and thermistor voltage dividers, power and supporting circuitry on one board. The AD5933 board, amplifiers and electrodes will stay as separate components. The goal is less wiring and a more compact device.

## Working with the other sub-teams

The electrical work connects to the rest of the team:

- **Hardware** is designing the patch and its enclosure in CAD, and works with us so the designs meet the electrical specifications.
- **Testing and protocol** is making a PNIPAM hydrogel tissue model. It swells below about 32 °C and shrinks above it, so it can mimic tissue swelling from fluid buildup and be reused across trials. We will compare temperature and strain readings before and after simulated infiltration.
- **Software** reads and timestamps every sensor channel on the Arduino, calibrates a baseline right after the patch is placed, and flags readings that move past adjustable thresholds. Next it will use multi-signal rules and then a logistic regression model trained on labeled data, scored on sensitivity, specificity, false-alarm rate and time to detection.

## Where the project stands

IVIE is still in development. The design, circuits and detection approach are in place, but most of the building and testing is still ahead of us:

- **Build the prototype:** assemble a working patch and enclosure with all three sensors connected.
- **Finish the PCB:** complete the custom board, have it made, and move the firmware onto it.
- **Testing and validation:** run the hydrogel trials, build a labeled dataset, and check how reliably the sensors detect simulated infiltration.
- **On-device detection:** run the detection model on the device to drive the LED and buzzer alerts.
