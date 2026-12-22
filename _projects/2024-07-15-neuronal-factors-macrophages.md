---
layout: project
title: Effect of Neuronal Secreted Factors on Cytokine Production by Macrophages
description: A summer research project at the Feinstein Institutes for Medical Research testing how factors released by neurons change the cytokines that macrophages produce.
technologies:
  - Cell culture
  - ELISA
  - Neuroimmunology
  - One-way ANOVA
featured: false
image: /assets/images/feinstein-hero.jpg
imagealt: Bar graphs of TNF, IL-6 and IL-1β levels from macrophages treated with neuronal conditioned medium
---

## Overview

In the summer of 2024, before my senior year of high school, I was a Summer Visiting Scholar at the Feinstein Institutes for Medical Research (Northwell Health). I carried out an independent research project in Dr. Kevin Tracey's neuroimmunology lab, mentored by Dr. Huan Yang and working with Timothy Morgan. I presented the results as a research poster.

## Background

The immune system and the nervous system work closely together. Immune organs such as the spleen, bone marrow and lymph nodes are connected to nerves, and immune cells carry receptors for the chemical signals that neurons release, such as neurotransmitters and neuropeptides. Problems in this communication play a part in allergies, chronic inflammation and autoimmune disease.

Macrophages are immune cells that signal to other cells by releasing proteins called cytokines, including TNF, IL-6, IL-1β and HMGB1. My question was: **how do factors released by neurons affect the cytokines that macrophages release?**

## Cell models

- **F11 cells** stood in for neurons. They are a hybrid of rat dorsal root ganglion cells and a mouse neuroblastoma cell line.
- **RAW 264.7 cells** stood in for macrophages. They are a mouse macrophage cell line.

## Experimental design

<img src="{{ site.baseurl }}/assets/images/feinstein-design.webp" alt="Experimental design: step 1, collect F11 conditioned medium; step 2, treat RAW 264.7 cells and measure cytokines by ELISA" width="738" height="281" style="display:block; width:100%; max-width:738px; height:auto; margin:0 auto;">

1. **Collect conditioned medium.** I replaced the F11 cells' growth medium with Opti-MEM and let them grow for 48 hours. The cells released their secreted factors into this medium, which I then collected as "conditioned medium."
2. **Treat the macrophages.** I treated RAW 264.7 cells with different amounts of the conditioned medium for 16 hours, either on its own or together with LPS, a bacterial molecule that triggers inflammation.
3. **Measure cytokines.** I collected the liquid from each well and used ELISA assays to measure how much of each cytokine the macrophages had released. Each condition had 6 samples, and I compared the groups with a one-way ANOVA.

## Results

<img src="{{ site.baseurl }}/assets/images/feinstein-results.webp" alt="Figures 1 to 6: TNF, IL-6 and IL-1β levels from macrophages treated with F11 conditioned medium, alone and with LPS" width="738" height="620" style="display:block; width:100%; max-width:738px; height:auto; margin:0 auto;">

<img src="{{ site.baseurl }}/assets/images/feinstein-hmgb1.webp" alt="Figure 7: HMGB1 levels from macrophages treated with F11 conditioned medium, alone and with LPS" width="393" height="196" style="display:block; width:100%; max-width:393px; height:auto; margin:1.5rem auto 0;">

The neuronal factors changed each cytokine differently, and the effect depended on whether the macrophages were also stimulated with LPS:

| Cytokine | Conditioned medium alone | Conditioned medium with LPS |
|---|---|---|
| TNF | Decreased | No effect |
| HMGB1 | Increased | No effect |
| IL-6 | Increased | Decreased |
| IL-1β | Increased | Increased |

When I repeated the assays with conditioned medium that had been heat-treated, I got the same results, which means the factors acting on the macrophages are heat-resistant.

## Conclusion

These results point to a complex neuro-immune interaction: factors released by neurons can turn inflammation up or down depending on the situation the immune cells are in.

The study had limits. F11 cells are an imperfect model of real neurons, I ran a limited number of trials, and all of the experiments were done in cell culture rather than in living animals. Future work would identify which specific factors in the F11 conditioned medium act on the macrophages, and explore treatments that make use of these neuro-immune interactions.
