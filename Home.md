PHASE computes the phase shifts of light-pulse atom interferometers numerically. It propagates both arms through the gravitational field with 45-digit `Decimal` precision and returns the propagation, separation and laser phase, without the approximations of the usual analytic derivations.

The [README](https://github.com/MichaelWernerPhysics/PHASE#readme) gives the overview and a quickstart. This wiki goes into the details: how to describe an interferometer, what every option of `numerical_phases` does, which physics is in the model, and how accurate the results are.

This wiki describes PHASE **0.2.0**.

## Getting started

- [Installation](Installation): pixi or pip, and how to check the installation.
- [Defining an interferometer](Defining-an-Interferometer): pulses, momentum and internal states, k-vectors, lasers.
- [Computing phases](Computing-Phases): `numerical_phases`, its options and return value, differential measurements and gradiometers.

## Background

- [Physics model](Physics-Model): the three phase contributions, the finite speed of light, Doppler tuning, internal states and gravitational waves.
- [Signals and noise](Signals-and-Noise): gravitational waves, laser phase noise, mirror jitter, gravity gradient noise, test masses and tides.
- [Accuracy and validation](Accuracy-and-Validation): numerical precision, time steps and the comparison with analytic results.

## Help and community

- [FAQ and troubleshooting](FAQ)
- [Contributing](Contributing)
- [Publications](Publications) that used PHASE

Questions and bug reports go to the [issue tracker](https://github.com/MichaelWernerPhysics/PHASE/issues).

## Roadmap

The [PHASE Roadmap](https://github.com/users/MichaelWernerPhysics/projects/1) board collects the planned work, each item as an issue. Planned after version 1.0:

- Trajectories in three dimensions, with the Coriolis and Eötvös effect and wavefront aberrations.
- Finite pulse durations: box pulses first, then arbitrary pulse shapes.
- Dark matter signals.
- Parallel computing on CPU clusters and GPUs.
- The symbolic analysis of the phase shift.
