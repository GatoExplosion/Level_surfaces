# Level Surfaces and Topographic Models

[![Course](https://img.shields.io/badge/Course-MATG1046-0f6b5b)](#academic-information)
[![Institution](https://img.shields.io/badge/Institution-ESPOL%20%7C%20FCNM-16202a)](#academic-information)
[![Term](https://img.shields.io/badge/Term-II%20PAO%202026-b45309)](#academic-information)
[![GitHub](https://img.shields.io/badge/GitHub-@GatoExplosion-181717?logo=github)](https://github.com/GatoExplosion)

Interactive vector calculus project for **MATG1046 — Vector Calculus** at the **Faculty of Natural Sciences and Mathematics (FCNM)**, **Escuela Superior Politécnica del Litoral (ESPOL)**. It combines a Python exploration notebook with a client-side 3D/2D web simulator for level surfaces, gradients, tangent planes, and topographic elevation models.

## Table of Contents

- [Academic Information](#academic-information)
- [Features & Recent Progress](#features--recent-progress)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Usage Notes](#usage-notes)
- [Repository & Author](#repository--author)

## Academic Information

- **University:** Escuela Superior Politécnica del Litoral (ESPOL)
- **Faculty:** Faculty of Natural Sciences and Mathematics (FCNM)
- **Course:** MATG1046 — Vector Calculus
- **Instructor:** M.Sc. Jonathan Solís
- **Academic Term:** II PAO 2026
- **Location & Date:** Guayaquil, November 2026

### Team Members

- Andrade Guerrero Antonella Dileydi
- Malave Andrade Alexander Joel
- Salazar Torres Justin Gerard
- Zambrano Acosta Juan David

## Features & Recent Progress

- **Python Notebook (`01_superficies_nivel.ipynb`):** Numerical exploration of level surfaces using `NumPy` and `Plotly`.
- **Interactive Web Simulator (`index.html`):**
  - **Extended Math Parser & Keypad:** Normalizes common symbols (`×`, `÷`, `−`, `²`, `³`, `π`, `**`, `ln`), supports implicit multiplication (`2x`, `3(x+y)`), provides an on-screen math keyboard, and validates allowed functions (`sin`, `cos`, `tan`, `sec`, `csc`, `cot`, `asin`, `acos`, `atan`, `sinh`, `cosh`, `tanh`, `sqrt`, `cbrt`, `exp`, `log`, `log10`, `log2`, `abs`, `floor`, `ceil`, `round`, `sign`, `min`, `max`).
  - **3D Isosurfaces & 2D Slices:** Single-level `k` exploration with animation, multi-level comparison, slice sweeping, axis/range controls, and a laptop performance preset. Surfaces are translucent so interior vectors remain visible, and the default mesh density is 30.
  - **Interactive Point Selection:** Clicking a rendered object in the 3D plot moves point `P` and updates the gradient, tangent plane, directional derivative, and vectors.
  - **Gradient & Tangent Plane:** Evaluates `∇f(P)`, displays the `k = f(P)` surface, and computes the tangent plane equation. Results are presented in separate cards with a spacious layout.
  - **Directional Derivative:** States whether `f` increases, decreases, or remains unchanged, draws the angle between `∇f` and the unit vector `û`, and offers presets for maximum ascent, maximum descent, and zero change.
  - **3D Vector Display:** Draws `∇f` and `û` as labeled arrows with distinct colors.
  - **Mathematical Notation:** Renders formulas and results with KaTeX (requires an internet connection).
  - **Improved Layout:** Places the 3D and 2D plots side by side on wide screens, uses fewer contour lines, reorganizes the slice toolbar, shows opaque axis panes, and removes hover guide lines.
  - **Dynamic Topographic Model:** Includes a reference terrain showcase and a live `h(x, y) = f(x, y, 0)` relief view with contour lines and steepest-ascent vectors (`∇h`) tied to the active formula.
  - **Export & Sharing:** PNG downloads for 3D and 2D plots plus shareable URLs encoding the current state.

## Project Structure

```text
Level_surfaces/
├── 01_superficies_nivel.ipynb
├── index.html
└── README.md
```
