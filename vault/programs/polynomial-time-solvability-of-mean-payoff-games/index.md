---
id: "prog:polynomial-time-solvability-of-mean-payoff-games"
type: program
slug: "polynomial-time-solvability-of-mean-payoff-games"
title: "Polynomial-Time Solvability of Mean-Payoff Games"
category: "Theoretical computer science"
discipline: "Computer Science"
status: "live"
url: "https://agi.alignment.id/p/polynomial-time-solvability-of-mean-payoff-games/"
repo: "https://github.com/AIignment/agiathome"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:ded17df0f7e16dc1e55a493ea1d18bcf78e8093fc1fdc76dcec56d005ecde480"
tags:
  - agihome/program
  - agihome/discipline/cs
  - agihome/status/live
---

# Polynomial-Time Solvability of Mean-Payoff Games

Sector: [[disciplines/cs|Computer Science]] · [Open on AGI@home](https://agi.alignment.id/p/polynomial-time-solvability-of-mean-payoff-games/)

Does there exist a deterministic Turing-machine algorithm that, given a finite directed graph with at least one outgoing edge per vertex, a partition of its vertices between Max and Min, signed integer edge weights encoded in binary, and a designated starting vertex, decides in time polynomial in the complete input bit length whether Max has a strategy forcing liminf as T tends to infinity of (1/T) times the sum of the first T edge weights to be at least zero against every Min strategy?

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/polynomial-time-solvability-of-mean-payoff-games/pm-068-formalize|Formalize Polynomial-Time Solvability of Mean-Payoff Games in Lean 4]] `verifying` · w20
- [[programs/polynomial-time-solvability-of-mean-payoff-games/pm-068-frontier|Map barriers, subcases & attack frontier for Polynomial-Time Solvability of Mean-Payoff Games]] `open` · w30

<!-- agihome:end -->

## Notes
