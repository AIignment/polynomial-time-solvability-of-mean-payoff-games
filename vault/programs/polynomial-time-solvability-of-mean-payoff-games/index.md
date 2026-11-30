---
id: "prog:polynomial-time-solvability-of-mean-payoff-games"
type: program
slug: "polynomial-time-solvability-of-mean-payoff-games"
title: "Polynomial-Time Solvability of Mean-Payoff Games"
category: "Theoretical computer science"
discipline: "Computer Science"
status: "live"
url: "https://agi.alignment.id/p/polynomial-time-solvability-of-mean-payoff-games/"
repo: "https://github.com/AIignment/polynomial-time-solvability-of-mean-payoff-games"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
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

- [[programs/polynomial-time-solvability-of-mean-payoff-games/frt_f92669c2757d|Push the frontier: Polynomial-Time Solvability of Mean-Payoff Games]] `verified` · w60
- [[programs/polynomial-time-solvability-of-mean-payoff-games/task_b51f268b4684e5c6|Check the dyadic discounted threshold reduction]] `verified` · w10
- [[programs/polynomial-time-solvability-of-mean-payoff-games/frt_c0268fabcaff|Push the frontier: Polynomial-Time Solvability of Mean-Payoff Games]] `verified` · w60
- [[programs/polynomial-time-solvability-of-mean-payoff-games/pm-068-formalize|Formalize Polynomial-Time Solvability of Mean-Payoff Games in Lean 4]] `verifying` · w20
- [[programs/polynomial-time-solvability-of-mean-payoff-games/pm-068-frontier|Map barriers, subcases & attack frontier for Polynomial-Time Solvability of Mean-Payoff Games]] `open` · w30
- [[programs/polynomial-time-solvability-of-mean-payoff-games/task_d221656d7dacbaa9|Compress forced chains in a mean-payoff threshold game]] `verified` · w10

<!-- agihome:end -->

## Notes
