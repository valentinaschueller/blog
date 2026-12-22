---
title: "Serial PinT: ParaDiagLR.jl"
description: ""
date: 2026-08-15
draft: true
tags:
  - research
  - english
---

> *I aim to have one short summary post for each of my active/finished research projects. This is one of them.*

Daniel Appelö's PhD course on low-rank methods in spring 2026 lead to a small project where we wrote a very fast heat equation solver based on the diagonalization ideas from ParaDiag-I.
For general linear heat equations with source terms in 3D, it will be 2nd order convergent and cost grows as O(m^2 + n log n), where m is the number of unknowns in time, and n the number of unknowns in each spatial dimension.

The solver makes use of Tucker tensors, crossDEIM, and some neat ideas for quickly computing/applying eigendecompositions.
It's pretty neat!

See also:
- [the code](https://github.com/valentinaschueller/ParaDiagLR.jl/)
- [the preprint on arXiV]()


***Collaborators:** [Daniel Appelö](https://sites.google.com/vt.edu/appel-high-order-group) (Virginia Tech), [Philipp Birken](https://www.maths.lu.se/staff/philipp-birken) (Lund University).*
