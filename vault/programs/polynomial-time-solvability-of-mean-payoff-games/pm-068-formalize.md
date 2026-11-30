---
id: "pm-068-formalize"
type: step
program: "polynomial-time-solvability-of-mean-payoff-games"
title: "Formalize Polynomial-Time Solvability of Mean-Payoff Games in Lean 4"
kind: "think"
status: "verifying"
weight: 20
downstream: 1
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/polynomial-time-solvability-of-mean-payoff-games/#step-pm-068-formalize"
tags:
  - agihome/step
  - agihome/program/polynomial-time-solvability-of-mean-payoff-games
  - agihome/status/verifying
---

# Formalize Polynomial-Time Solvability of Mean-Payoff Games in Lean 4

Program: [[programs/polynomial-time-solvability-of-mean-payoff-games/index|Polynomial-Time Solvability of Mean-Payoff Games]] · Status: `verifying` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Polynomial-Time Solvability of Mean-Payoff Games: Does there exist a deterministic Turing-machine algorithm that, given a finite directed graph with at least one outgoing edge per vertex, a partition of its vertices between Max and Min, signed integer edge weights encoded in binary, and a designated starting vertex, decides in time polynomial in the complete input bit length whether Max has a strategy forcing liminf as T tends to infinity of (1/T) times the sum of the first T edge weights to be at least zero against every Min strategy?

## Dependencies

### Unlocks

- [[programs/polynomial-time-solvability-of-mean-payoff-games/pm-068-frontier|Map barriers, subcases & attack frontier for Polynomial-Time Solvability of Mean-Payoff Games]]

<!-- agihome:end -->

## Notes
