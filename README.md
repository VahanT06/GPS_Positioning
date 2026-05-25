# GPS Positioning via Non-Linear Equations

An exploration of computational methods used to solve the 2D and 3D problems behind GPS. This project implements, visualizes, and stress-tests numerical methods to track coordinates using noisy satellite telemetry.

---

## Project Overview & Motivation

At the heart of modern satellite navigation lies a geometric challenge: translating the time it takes for multiple signals to reach a receiver into an exact physical location. 

In a perfect world, intersecting spheres/circles would cleanly point to a single coordinate. However, real-world GPS signals are constantly distorted by atmospheric interference, orbital clock drifts, and structural blocks—turning exact distance constants into noisy approximations. 

This project explores **two distinct computational approaches** to solve this uncertainty:
1. **Linearized Least-Squares (Direct approach)**
2. **Newton's Iterative Optimization (Numerical approach)**

---

## ️ Description of Implemented Methodologies

| Methodology | Concept | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Linearized Least-Squares** | Subtracts equations to eliminate quadratic ($x^2, y^2$) terms, mapping the system into an $Ax = b$ linear matrix. | Fast, single-step deterministic solution. | Amplifies noise patterns unevenly across dimensions. |
| **Newton's Method** | Starts with a baseline coordinate guess and step-updates via partial derivative fields. | Highly robust against random atmospheric noise. | Requires a reasonable initial guess to guarantee convergence. |

---

## Simulation Design & Error Analysis

The notebook simulates a controlled tracking landscape to benchmark performance metrics:
* **Configuration:** $k = 6$ tracking satellites distributed over a $100 \times 100$ spatial coordinate grid.
* **Noise Insertion:** Continuous Gaussian perturbation variables spanning from `0` to `5` units of artificial signal degradation.
* **Metric Tracker:** Localization error is calculated directly via Euclidean distance:
  $$\text{Error} = \sqrt{(x_{\text{true}} - x_{\text{est}})^2 + (y_{\text{true}} - y_{\text{est}})^2}$$

### Features Included
* **2D Mapping Visuals:** Plots bounding target rings alongside true positioning benchmarks using `matplotlib.patches`.
* **3D Upgrade Case:** Scales the structural logic from 2D coordinates to a real-world 3D vector space $(x, y, z)$.

---

### Credits
* Background by [Alessandro Ferrari](https://images.unsplash.com/photo-1654280983312-110b5b422397?q=80&w=1332&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D) on [Unsplash](https://unsplash.com)
* The project was done in the scope of Numerical Analysis course at AUA