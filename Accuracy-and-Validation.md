## Numerical precision

`numerical_phases` and its wrappers compute with 45 significant digits in a local `decimal` context. All phases and trajectories are computed with it, so tiny effects remain visible next to a total phase of 1e8 rad.

- The local context also holds in worker threads, and your own `decimal` context stays unchanged. Your own arithmetic on the results runs at your precision (28 digits by default), and its rounding error is far below the discretization error.
- Before PHASE 0.2.0, `import phase` set the precision of the global context, so new threads started with Python's default of 28 digits.
- Floats keep their binary rounding error when they are converted. Use `Decimal("0.1")` instead of `0.1` if the last digits matter.
- The noise models, the gravity gradient noise and the test masses are evaluated with numpy in double precision. Their contributions are accurate to about 1e-16 of their own size.

## Time step

`time_discretization = n` splits every pulse separation into n steps (default 1000).

- **Trajectories:** exact in a homogeneous field, second order in the time step with a gradient or test masses (velocity Verlet: the height moves with the acceleration at the start of each step, the velocity with the mean of the accelerations at both ends).
- **Propagation phase:** PHASE integrates the Lagrangian along each step: the atom moves on a parabola within the step, and Simpson's rule on this parabola is exact in a homogeneous field and of fourth order otherwise. The phase is computed along the numerical trajectories, so with a gradient or test masses it inherits their second order error, see the gravity gradient term in the table below.

With the default of 1000 steps, the results hardly depend on the number of steps:

| Case | 1000 steps | 2000 steps |
| --- | --- | --- |
| [Butterfly](Defining-an-Interferometer#a-custom-geometry-the-butterfly), T = 0.5 s, homogeneous field, without the finite speed of light (exact: 0) | 1e-31 rad | -4e-32 rad |
| Gravity gradient term of a Bragg MZI (T = 1 s, v0 = 0, 283 rad), relative error against an exact calculation | 1.8e-12 | 4.4e-13 |
| The same MZI: error of the propagation and of the kick phase (opposite signs, they cancel in the total) | 4.1e-5 rad | 1.0e-5 rad |
| Finite speed of light correction, Bragg MZI (tutorial section 3) | 1.549525014351e1 rad | 1.549525014351e1 rad |
| Test mass signal (tutorial section 9) | -1.681805826e-3 rad | -1.681805826e-3 rad |

To check the convergence for a new geometry or a very local potential, compare the results for n and 2n steps.

Up to PHASE 0.2.0, the velocity of each step used only the acceleration at the end of the step (semi-implicit Euler). This made the trajectories and all three phase parts first order in the time step: In the Bragg MZI of the table, the propagation and the kick phase were each off by 0.24 rad and the separation phase by 0.49 rad at 1000 steps, cancelling to 5e-7 rad (2e-9 of the gradient term).

Until November 2026, PHASE summed the Lagrangian at the end points of the steps instead. That was first order in the time step: The error was large for each arm and only cancelled between the arms in symmetric geometries such as the Mach-Zehnder interferometer. For the butterfly, 2 k_eff g T² / n remained (7.9e4 rad for 1000 steps), and the finite speed of light correction, the gravity gradient term and test mass signals were off by 7e-4 to 1e-2 without the extrapolation 2 φ(2n) - φ(n).

## Runtime

On an Apple silicon Mac, for a Mach-Zehnder interferometer with T = 1 s:

| Configuration | Time |
| --- | --- |
| 1000 steps, without the finite speed of light | 0.02 s |
| 1000 steps, with the finite speed of light | 0.02 s |
| 2000 steps, with the finite speed of light | 0.04 s |
| with gravity gradient noise (10 modes) | 0.13 s |
| with a test mass | 0.5 s |
| Bragg LMT with n = 10 and n = 100, with the finite speed of light (split pulses) | 0.03 s and 0.15 s |

The whole tutorial runs in about five seconds.

## Comparison with analytic results

The tutorial ([examples/phase_tutorial.py](https://github.com/MichaelWernerPhysics/PHASE/blob/main/examples/phase_tutorial.py)) compares every result with the analytic expectation. These are its results with 1000 steps per pulse separation:

| Check | Analytic expectation | Relative deviation |
| --- | --- | --- |
| Bragg MZI, T = 1 s and T = 0.1 s | -k_eff g T² | 0, the 28 digits of the comparison (3e-40, 9e-40 with 45 digits) |
| Gravity gradient term, two launch conditions | k_eff Γ T² (z₀ + (v₀ + v_rec / 2) T - 7/12 g T²) | 1.2e-6: the terms of order Γ² T² |
| Recoil term in the gradient, n = 5, T = 0.2 s | ħ (n k_eff)² Γ T³ / (2m) | 9.7e-7 |
| Finite speed of light, Bragg MZI, 1000 and 2000 steps | 3 k_eff g T² (g T - v) / c | 7.5e-8, the higher orders in 1/c |
| Sr clock MZI, light up and down | ∓ k g T² | 3.3e-9, the FSL corrections of order g T / c |
| Multi-diamond, Q = 1 to 3 diamonds, n = 1 and 10 | -Q n k g T² | 1.1e-11 for n = 1, the FSL corrections of order g T / c; 8.6e-8 / Q for n = 10, the timing of the split pulses (see [Defining an interferometer](Defining-an-Interferometer#pulse-types-and-k-vectors)) |
| Gradiometer, Δz = 5 m | -k_eff Γ T² Δz | 1.8e-6, the gradient terms of higher order |
| Tidal acceleration | -k_eff a T² | 9e-21, the 28 digits of the comparison (6e-33 with 45 digits) |
| Gravitational wave response, h = 2e-15 vs 1e-15 | ratio 2 | 2.000000 |

Run `pixi run tutorial` to reproduce the table. The tutorial compares the results in your `decimal` context, i.e. with Python's default of 28 digits (see [Numerical precision](#numerical-precision)). This limits the deviations of the Bragg MZI and of the tide: the tide is the difference of two phases of 1.6e8 rad, which 28 digits resolve to about 1e-20 rad. With `decimal.getcontext().prec = 45` before the tutorial, they are 3e-40, 9e-40 and 6e-33. Before PHASE 0.2.0, the tutorial printed these as well, since `import phase` set the precision of the global context.

Up to PHASE 0.2.0, the finite speed of light correction was 1.549525030423e1 rad (deviation 8.5e-8): the laser phase of two-photon pulses saw the Doppler tuning (see [Physics model](Physics-Model#doppler-tuning)).

The test suite (`pixi run test`) has its own analytic checks and runs the tutorial as a smoke test.

One of them checks the absolute gravitational wave response of a gradiometer, set up as in Fig. 3 of the [gravitational wave paper](Publications): Sr clock transition (698 nm), Q = 5 diamonds, n = 1, T = 0.5 s, f = 1 Hz, ensembles 69.3274 m apart, h = 1e-15. The numerical response, 6.2406e-6 rad, agrees with the formula of the paper, 2 Q n k h L sinc(n ω L / 2c) cos(ω (n - 1) L / 2c) cos(ω L / 2c), to a relative deviation of 7e-12 for light up and 5e-11 for light down. These deviations do not change between 100 and 3000 steps, and they scale with the strain (checked from h = 1e-21 to h = 1e-9), so they do not limit the strain that PHASE resolves. With n = 3 and n = 4, each pulse is split into single photon pulses, and the responses, 1.8722e-5 rad and 2.4963e-5 rad, agree with the formula to 9e-11 and 2.1e-10 (relative).

The same check runs for two-photon pulses (Rb, k_eff = 4π / 780 nm, T = 0.5 s, f = 1 Hz, L = 69.3274 m, mirror at z = -1 m, upper laser at z = 101 m): a Bragg and a Raman gradiometer (resonant pair, k_1 - k_2 = ω_0 / c) both respond with 2 k_eff h L to a relative deviation of 1e-11, with 100 and with 1000 steps. For Raman pulses, the propagation phase carries the share (k_1 - k_2) / k_eff = 8.8e-6 of the response, measured to a relative deviation of 2e-6. A single Bragg or Raman MZI agrees with the leading order estimate of [Physics model](Physics-Model#gravitational-waves) to 6e-10 (mirror at z = -1 m) and 4e-11 (mirror at z = -30 m).
