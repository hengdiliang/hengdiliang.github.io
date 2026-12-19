---
layout: ocean
title: Forward and inverse modeling
collection: research
permalink: /research/AWESOMEOCIM
kind: methods
question: "Which processes can explain the patterns we observe in the ocean?"
excerpt: "I use inverse models for top-down, observation-constrained inference and forward models for bottom-up, theory-driven prediction."
---

I study ocean biogeochemistry from two directions. I work backward from observations to infer how the ocean functions, and forward from theory to predict what we should observe.

## Inverse models

My **top-down (observation-constrained)** approach begins with measurements of ocean chemistry. I use inverse models (e.g., [AWESOME OCIM](https://www.sciencedirect.com/science/article/abs/pii/S0009254119305327)) to estimate the rates of physical, chemical, and biological processes that could account for those measurements.

Different combinations of rates can produce similar patterns. I examine which rates the observations constrain tightly and which remain uncertain.

## Forward models

My **bottom-up (theory-driven)** approach begins with a hypothesis about how individual processes work and interact. I translate that hypothesis into equations and use forward models (e.g., [MITgcm-darwin](https://darwin3.readthedocs.io/en/latest/phys_pkgs/darwin.html), [ClimaOceanBiogeochemistry](https://github.com/CliMA/ClimaOceanBiogeochemistry.jl)) to predict how ocean chemistry and biology change across space and time.

Comparing these predictions with observations helps me identify which mechanisms explain the patterns we see and where the theory needs refinement.

## How the approaches work together

Inverse models help me narrow the range of plausible explanations. Forward models let me test whether those explanations also predict what happens under different conditions. When the predictions diverge, I can identify which measurements would best distinguish between them.
