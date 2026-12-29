---
title: "ALBATROS: Hybrid Lattice-Boltzmann and RANS Overset Solver"
excerpt: "A C++/CUDA flow solver for rotors, wings and airfoils (private repository, version 1.0.0). Body-fitted grids that turn with the blades are solved with an implicit compressible finite-difference method, the wake is solved with a compressible lattice Boltzmann method on Cartesian boxes, and the two are coupled by overset interpolation. It computes hover, forward flight, landing, rotor noise, transonic wings and the separated flow behind a car shape on one GPU."
collection: portfolio
permalink: /portfolio/portfolio-7-albatros/
---

![Repository: private](https://img.shields.io/badge/Repository-Private-lightgrey?logo=github)

## 🔍 Project Overview

**ALBATROS** (**A**dvanced **L**attice-**B**oltzmann **A**nd **T**ime-accurate **R**ANS **O**verset **S**olver) is a C++/CUDA flow solver for rotors, wings and airfoils. It runs on one GPU. Version 1.0.0 was released in December 2026.

* **Body grids:** body-fitted grids that turn with the blades, solved with an implicit compressible finite-difference method (TENO5) at y+ ≈ 1.
* **Off-body grids:** fixed Cartesian boxes, solved with a compressible lattice Boltzmann method (D3Q19, HRR collision). The spacing doubles from box to box.
* **Adaptive refinement (after version 1.0.0):** cubic blocks of 8 x 8 x 8 nodes are placed where the vorticity is large and move with it during the run.
* **Coupling:** the two solvers exchange flow variables by overset interpolation at every step.
* **Turbulence models:** SST-IDDES (default), SST, SA and SA-IDDES. The transition model of Langtry and Menter (2009) is an option.
* **Rotor functions:** prescribed blade deformation, trim to a target thrust and hub moments, a fuselage at rest beside the turning blades, a no-slip ground, and a hub that moves along a given path.
* **Noise:** FW-H equation on the blade surface or on a permeable surface, computed on the GPU.
* **Output:** loads, wall pressure, time means, and the 3-D flow field at fixed intervals for ParaView.

<figure>
  <img src="{{ '/assets/images/portfolio-7-albatros/hart2_iso.jpg' | relative_url }}" alt="Vortices of the HART II rotor with fuselage">
  <figcaption>HART II rotor with fuselage in descent, SST-IDDES: iso-surface of Q colored by the velocity relative to the free stream.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/portfolio-7-albatros/landing.gif' | relative_url }}" alt="Flow of a landing rotor in the plane through the shaft">
  <figcaption>Caradonna-Tung rotor landing from 1.5 to 0.5 radii above a no-slip ground, SST-IDDES, 17.0 million nodes: flow in the plane through the shaft.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/portfolio-7-albatros/rings.gif' | relative_url }}" alt="Two vortex rings followed by refined grid blocks">
  <figcaption>Adaptive refinement: two vortex rings and the blocks that follow them, no turbulence model, 4.5 to 5.0 million nodes. The same box with the finest spacing everywhere would need 221 million.</figcaption>
</figure>

## ✅ Validation

The results are compared with tests. The ground effect is compared with a formula.

<table>
  <thead>
    <tr><th>Case</th><th>Turbulence model</th><th>Result</th></tr>
  </thead>
  <tbody>
    <tr><td>Caradonna-Tung rotor in hover, tip Mach 0.439</td><td>SST</td><td>Thrust coefficient +3.3%, sectional lift within 5%</td></tr>
    <tr><td>Caradonna-Tung rotor in hover, tip Mach 0.877</td><td>SST-IDDES</td><td>Thrust coefficient +12%, shock position within about 0.03 chord</td></tr>
    <tr><td>HVAB rotor in hover, tip Mach 0.65, measured blade deformation</td><td>SST-IDDES</td><td>Thrust coefficient -1.4%, torque coefficient -4.3%, figure of merit +2.2%. The section load is about 20% low at 87 to 90% of the radius</td></tr>
    <tr><td>HART II rotor in descent, trimmed, measured blade deformation, with fuselage</td><td>SST-IDDES</td><td>Blade-vortex interaction noise +1.8 dB on the advancing side and +0.2 dB on the retreating side. The mean section load at 87% of the radius is 12% low</td></tr>
    <tr><td>UH-1H model rotor, tip Mach 0.88 to 0.92</td><td>SST-IDDES</td><td>Peak pressure of the high-speed impulsive noise -12 to +6%</td></tr>
    <tr><td>Rod-airfoil, broadband noise</td><td>SST-IDDES</td><td>Band levels -4.7 to +1.0 dB, shedding Strouhal number 0.22 (test 0.19)</td></tr>
    <tr><td>Rotor above the ground, hub height 0.5 to 4 radii</td><td>SST-IDDES</td><td>Thrust ratio within 4% of the formula of Cheeseman and Bennett</td></tr>
    <tr><td>CRM wing-body, Mach 0.85, lift coefficient 0.5</td><td>SST-IDDES</td><td>Drag coefficient 0.0254 (test 0.0256, OVERFLOW 0.0254), angle of attack 2.40° (test 2.79°)</td></tr>
    <tr><td>Ahmed body above the ground, slant angle 25°</td><td>SST-IDDES</td><td>Separation at the upper edge of the slant as in the test. The flow attaches again 74 mm ahead of the base (test 83 to 103 mm)</td></tr>
    <tr><td>RAE 2822 airfoil, Mach 0.729</td><td>SST</td><td>Lift coefficient 0.7125 (test 0.743), shock at 0.52 chord (test 0.55)</td></tr>
    <tr><td>Transition on flat plates, T3A and T3A-</td><td>SST with transition model</td><td>Onset 18% and 9% ahead of the test</td></tr>
    <tr><td>Vortex crossing a grid boundary</td><td>none</td><td>Second-order convergence (order 1.98 to 1.99)</td></tr>
  </tbody>
</table>

<figure>
  <img src="{{ '/assets/images/portfolio-7-albatros/hvab_iso.jpg' | relative_url }}" alt="Vortices and vorticity of the HVAB rotor in hover">
  <figcaption>HVAB rotor after 10 revolutions, SST-IDDES, 32.4 million nodes: iso-surface of Q and vorticity in a plane through the axis.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/portfolio-7-albatros/rod_flow.jpg' | relative_url }}" alt="Flow of the rod-airfoil configuration">
  <figcaption>Rod-airfoil configuration, SST-IDDES: instantaneous flow in the mid-span plane.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/portfolio-7-albatros/crm_surf.png' | relative_url }}" alt="Surface pressure and skin friction of the CRM wing-body">
  <figcaption>CRM wing-body at Mach 0.85, SST-IDDES, 13.76 million nodes: surface pressure and skin friction.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/portfolio-7-albatros/ahmed_shape.png' | relative_url }}" alt="Shape and surface grids of the Ahmed body">
  <figcaption>Ahmed body, slant angle 25°: shape and surface grids.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/portfolio-7-albatros/ahmed25_flow.png' | relative_url }}" alt="Mean flow of the Ahmed body against the test">
  <figcaption>Ahmed body, slant angle 25°, SST-IDDES, 20.8 million nodes: mean streamwise velocity and velocity profiles. Test: H. Lienhart and S. Becker (2003), ERCOFTAC Classic Collection. IDDES: E. Guilmineau et al. (2016).</figcaption>
</figure>

## 🧪 Technical Skills Demonstrated
* **Languages:** C++, CUDA, Python
* **Methods:** Lattice Boltzmann method, implicit finite-difference schemes, overset grids, hybrid RANS/LES, FW-H acoustics
* **Applications:** Rotor hover and forward flight, ground effect and landing, transonic wings, separated flow behind a car shape, blade-vortex interaction noise, high-speed impulsive noise, broadband noise
