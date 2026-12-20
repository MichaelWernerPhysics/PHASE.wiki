## `AtomOutsideBaselineError`

An atom has left the space between the lasers before the detection. There, the light cannot reach it, and the phase has no meaning. The message gives the heights the arm reaches. Check the launch velocity against the pulse separations, or move the lasers (`lower_laser_height`, `baseline`). For a sequence of Q diamonds (duration 2 Q T), the launch velocity v₀ = Q g T brings the atoms back to the launch height at the end.

## "… pulse needs the k-vectors of both beams"

Bragg and Raman pulses need `k_vector = [k_1, k_2]` in their `LightPulse`, e.g. `[k_eff / 2, k_eff / 2]`. A single number is for single photon pulses.

## "Pulse … is a Bragg pulse, but changes the internal state"

Two-photon pulses that change the internal state have the type `"Raman"`, those that keep it `"Bragg"`. The `Interferometer` checks the type of each pulse against the internal state lists of both arms. See [Defining an interferometer](Defining-an-Interferometer#pulse-types-and-k-vectors).

## "… changes the internal state, so an odd number changes it" (or "so an even number keeps it")

With the finite speed of light, each photon of a single photon pulse changes the internal state, also for one photon momentum per pulse. An arm that goes from g to e (or back) needs an odd number of photon momenta, an arm that keeps its internal state an even number. Photon momenta without a change of the internal state are Bragg pulses: A single photon MZI with all arms in g and n = 1, e.g. `mach_zehnder(..., interaction_type = "Single_Photon", clock = False)`, only works without the finite speed of light. With it, use `clock = True` and `include_internal_state_changes = True`. `mach_zehnder` and `create_MZI` set the internal states for odd and even n. See [Defining an interferometer](Defining-an-Interferometer#pulse-types-and-k-vectors).

## "… the first photon of each arm needs light travelling down" (or "up")

The `direction` of a single photon LMT pulse is the light direction of its first photon, and the light alternates from there. Absorption (g to e) kicks the atom along the light, stimulated emission (e to g) against it. If no arm can start with the given direction, set the other one. For example, the closing pulse of a clock MZI with an even n kicks an arm in g against the direction of the first pulse, so its light comes from the other laser. `mach_zehnder` and `create_MZI` do this for you.

## "Single photon transitions with the finite speed of light need include_internal_state_changes = True"

The laser phase of a single photon transition does not depend on the trajectory; the signal comes from the time in the excited state. Pass `include_internal_state_changes = True`, or switch off the finite speed of light (`include_FSL_contribution = False, include_Doppler_effect = False`) for the textbook result.

## "The single photon frequency k_effective c … does not match clock_frequency"

With the finite speed of light, the photon has to carry the transition energy. Set `clock_frequency = k * c` (with `c = Decimal(scipy.constants.speed_of_light)`), as `mach_zehnder(..., clock_frequency = k * c)` does.

## "Single photon pulses with the finite speed of light need the light direction"

Set the `direction` of the `LightPulse`: `"Up"` for light from the lower laser, `"Down"` for light from the upper laser. Bragg and Raman pulses have no direction. See [Defining an interferometer](Defining-an-Interferometer#pulse-types-and-k-vectors).

## The total phase is huge

A two-photon MZI of Rubidium (k_eff = 4π / 780 nm) with T = 1 s has a phase of -1.6e8 rad, that is -k_eff g T². Effects of interest are usually small parts of it. Compute them as a difference of two runs, see [Computing phases](Computing-Phases#working-with-differences).

## My gravitational wave has no effect

Gravitational waves act through the light travel time. Keep `include_FSL_contribution = True` (the default). Up to PHASE 0.2.0, Bragg and Raman interferometers showed almost no response (1e-11 of the signal), see [Physics model](Physics-Model#gravitational-waves).

## My laser phase noise or mirror jitter has no effect

Both need two things: the noise source in `interferometer.noise` (`"Laser Phase"`, `"Mirror Jitter"`) and the random phases (`random_phases_laser_noise`, `random_phases_mirror_jitter`). Random phases without the noise source are ignored, and PHASE warns about it. Mirror jitter only enters two-photon pulses.

## "random_phases_laser_noise needs one random phase per line of the noise model"

Pass one phase per line, e.g. `rng.uniform(0, 2 * np.pi, len(laser_noise.frequencies_and_noise))`. After `set_white_phase_noise(number_of_lines = …)` or `set_white_mirror_jitter(number_of_lines = …)`, the number changes. See [Signals and noise](Signals-and-Noise#laser-phase-noise).

## The laser phase noise of my gradiometer is exactly zero

That is expected. Both interferometers of a single photon gradiometer see the same pulses, so the noise cancels in the difference. In a two-photon gradiometer, only the noise of laser 1 cancels.

## How many time steps do I need?

The default of 1000 steps per pulse separation resolves the gravity gradient term to about 1e-12 and the finite speed of light and test mass terms to about 1e-9 (relative). For a new geometry or a very local potential, compare the results for n and 2n steps, see [Accuracy and validation](Accuracy-and-Validation#time-step).

## I lose precision in parallel runs

Not since PHASE 0.2.0: `numerical_phases` and its wrappers compute with 45 digits in a local `decimal` context, also in worker threads, and leave your own context unchanged.
Before 0.2.0, `import phase` set the precision per thread, and a thread pool needed `decimal.getcontext().prec = 45` in every worker.

## Does PHASE run on GPUs or clusters?

Not yet. `Decimal` runs on the CPU only, and a GPU computes with 16 digits (float64) instead of 45. For scans, run `numerical_phases` in several processes, e.g. with `concurrent.futures.ProcessPoolExecutor`. Parallel computing on CPU clusters and GPUs is on the [roadmap](Home#roadmap).

## `ModuleNotFoundError: No module named 'phase'` after `pixi install`

Is the repository in a folder synced by iCloud? See [Installation](Installation#known-pitfall-cloud-synced-folders).

## Can PHASE do rotations, three dimensions or finite pulse durations?

Not yet. PHASE is one-dimensional, and the pulses are instantaneous kicks. Both are planned: trajectories in three dimensions with the Coriolis and Eötvös effect and wavefront aberrations, and finite pulse durations, first box pulses, then arbitrary pulse shapes. See the limitations in the [README](https://github.com/MichaelWernerPhysics/PHASE#known-limitations) and the [roadmap](Home#roadmap).

## How do I cite PHASE?

As given in [CITATION.cff](https://github.com/MichaelWernerPhysics/PHASE/blob/main/CITATION.cff). GitHub shows the citation under "Cite this repository" on the repository page. The DOI [10.5281/zenodo.24396681](https://doi.org/10.5281/zenodo.24396681) refers to all versions; Zenodo lists a separate DOI for each version.
