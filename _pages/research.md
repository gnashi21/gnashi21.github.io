---
layout: single
title: "Research"
permalink: /research/
author_profile: true
---

I work at the intersection of probability, computation, and biology.

## Learning gene regulatory networks

Genes switch each other on and off, and gene expression is noisy. I develop Bayesian methods that use this noise to learn which genes regulate one another. The approach models gene expression with the chemical Langevin equation and needs only steady-state data, so it does not depend on observing how expression changes over time.

[Paper](https://doi.org/10.1098/rsif.2026.0040) · [Preprint](https://www.biorxiv.org/content/10.64898/2026.01.10.698684v1) · [Code](https://github.com/gnashi21/Bayesian-Inference-of-Gene-Regulatory-Networks-at-Stochastic-Steady-State)

## Reinforcement learning for Hamiltonian Monte Carlo

Hamiltonian Monte Carlo is a standard tool for Bayesian inference, but its performance depends on settings such as the step size. I am developing CHART, a curriculum-based reinforcement learning framework that learns how to tune these settings. This is joint work with Jae Kyoung Kim's group at the Institute for Basic Science in South Korea, where I was a research intern in 2025.

## Plasmid inheritance and transport

Bacteria pass small DNA molecules called plasmids to their daughter cells. I use stochastic models to study how the number of plasmids and the way they cluster together affect how reliably they are inherited.

## Biocomputing

I develop differential equation models of engineered cell populations, working with experimental biologists in Matthew Bennett's lab at Rice University.
