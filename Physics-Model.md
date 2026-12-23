PHASE treats each arm of the interferometer as a classical trajectory and each laser pulse as an instantaneous momentum kick. The phase difference between the arms (upper minus lower) has three parts:

Δφ = Δφ_propagation + Δφ_separation + Δφ_laser

`numerical_phases` returns them in this order. Their sum is the measured phase.

PHASE is only designed for closed interferometers: both arms end with the same momentum and, for the nominal pulse times t_i, at the same height (without gravity gradients). With the difference n_i of the momentum transfers of pulse i to the upper and the lower arm, Σ n_i = 0 and Σ n_i t_i = 0. Examples are the Mach-Zehnder, the butterfly and the multi-diamond interferometer. Open sequences are not modeled completely, see [What is not modelled](#what-is-not-modelled).

## Propagation phase

The action along each arm, divided by ħ:

Δφ_propagation = (m / ħ) ∫ [L_upper(t) - L_lower(t)] / m dt,  with  L / m = v² / 2 - φ(z)

φ(z) is the potential energy per mass, e.g. φ(z) = g z - Γ z² / 2 for the model `"constant gradient"`. PHASE integrates along each time step of the trajectories: within a step, the atom moves on a parabola, and Simpson's rule on this parabola is exact in a homogeneous field. See [Accuracy and validation](Accuracy-and-Validation#time-step).

With `include_internal_state_changes = True`, the Lagrangian also contains the rest energy, L / m = -c² + v² / 2 - φ(z), and the excited state has the larger mass m (1 + ħ ω / (m c²)) with ω = `clock_frequency`. An arm in the excited state therefore accumulates the extra phase -ω t_e, and the gravitational redshift of this term is included. The constant -c² is the same in both states and cancels between the arms, which end at the same time. PHASE leaves it out and integrates only the extra rest energy -ħ ω / m of the excited state: L / m = (1 + ħ ω / (m c²)) (v² / 2 - φ(z)) - ħ ω / m in the excited state and v² / 2 - φ(z) in the ground state. With the constant, the action of an arm of 5 s would be about -4.5e17 m²/s, and its 45 significant digits would end at 1.4e-18 rad of propagation phase.

## Separation phase

In a closed interferometer, a small separation of the arms remains at the detection, e.g. from gravity gradients or the finite speed of light. The separation phase is

Δφ_separation = (m / ħ) v̄ (z_lower - z_upper)

at the detection, with the mean final velocity v̄ of both arms. It vanishes if both arms end at the same height.

## Laser phase

At each pulse, an arm that receives the momentum transfer Δp (in units of ħ k) picks up the phase Δp k (z - z_ref), evaluated where and when the light reaches that arm. The height is measured from the laser that emits the light:

- light travelling down: from the upper laser,
- light travelling up: from the lower laser,
- two-photon pulses: from the retro-reflection mirror.

With Doppler tuning, k of a single photon pulse changes from pulse to pulse. Measuring the height from the laser then keeps the phase independent of the choice of the origin z = 0.

For single photon transitions, the photon that changes the internal state imprints the phase of the light, with the wave number k_i = ω_i / c of the Doppler tuned laser (see [Doppler tuning](#doppler-tuning)). With the finite speed of light, the light carries the laser phase from the emission to the atom: along the light ray, k_i (z - z_laser) - ω_i (t - t_emission) = 0. The spatial part and the travel time cancel exactly, the photon imprints the laser phase of its emission time (see [Carrier phase](#carrier-phase)), and the signal comes from the different times the arms spend in the excited state (Graham et al., PRL 110, 171102 (2013), [10.1103/PhysRevLett.110.171102](https://doi.org/10.1103/PhysRevLett.110.171102)). An LMT pulse is then split into one single photon pulse per photon momentum (see [Finite speed of light](#finite-speed-of-light)), and each photon changes the internal state. Without the finite speed of light, the further photon momenta of an LMT pulse are pairs of counter-propagating photons: one absorbed from one laser, one emitted into the other. They keep the laser phase k (z - z_middle), with the middle z_middle between both lasers.

A two-photon pulse absorbs from laser 1 (the retro-reflected beam, k_1) and emits into laser 2 (the direct beam, k_2), with k_eff = k_1 + k_2. Both lasers run on fixed frequencies ω_j = k_j c, and the pulse imprints the phase of each laser at its own emission: p (φ_1(t_1) - φ_2(t_2)) with φ_j(t) = -ω_j t and the momentum transfer p. Both beams have to meet at the atom. Laser 1 takes the way via the mirror and laser 2 the direct way, so laser 2 is emitted later by 2 (z - z_mirror) / c. For the height z and the time t at which the light reaches the atom, this is the phase p [k_eff (z - z_mirror) - (ω_1 - ω_2) t], up to a constant that cancels in a closed interferometer. The part of -p (ω_1 - ω_2) t up to the emission of the pulse is the [carrier phase](#carrier-phase). The laser phase of two-photon pulses does not see the Doppler tuning, see [Doppler tuning](#doppler-tuning).

Laser phase noise and mirror jitter are added to the laser phase, see [Signals and noise](Signals-and-Noise).

### Carrier phase

The lasers run continuously. With `include_internal_state_changes = True`, the photon that changes the internal state carries the phase of the laser carrier at its emission, -ω t_emission, zero at t = 0: absorption adds it, stimulated emission subtracts it. The frequency is that of the light, ω = k c for single photon pulses and ω_1 - ω_2 = (k_1 - k_2) c for the two beams of a Raman pulse. The lower and the upper laser share the carrier phase. The Doppler tuning and the detuning are offsets that start with zero phase at the emission of each beam, as for a frequency that is set anew for every pulse, so the carrier phase does not contain them. A phase continuous chirp would instead cancel the gravity signal, as in a chirped gravimeter (see [Doppler tuning](#doppler-tuning)).

In a closed interferometer, the carrier phases cancel. For a laser on resonance, ω = ω_0 = `clock_frequency`, they also cancel the internal phase -ω_0 t_e of the excited state for any timing of the pulses. This is the continuous laser of Antoine and Bordé, Phys. Lett. A 306, 277 (2003), [10.1016/S0375-9601(02)01625-0](https://doi.org/10.1016/S0375-9601%2802%2901625-0), Eq. (19), and Wolf et al., Class. Quantum Grav. 28, 145017 (2011), [10.1088/0264-9381/28/14/145017](https://doi.org/10.1088/0264-9381/28/14/145017), Eq. (2.20), which gives (ω_0 - ω) (T_2 - T_1) for a Mach-Zehnder interferometer with the pulse separations T_1 and T_2. Raman beams `[k_eff / 2, k_eff / 2]` have ω_1 = ω_2 and are off resonance by ω_0; a resonant pair has k_1 - k_2 = ω_0 / c. Both only show in open interferometers, which PHASE does not model completely (see [What is not modelled](#what-is-not-modelled)). Without `include_internal_state_changes`, neither the internal phase nor the carrier phase enters.

Until December 2026, the laser phase was zero at every emission, and an open clock interferometer kept ω_0 (T_2 - T_1) (4e4 rad for 1 µs at ω_0 = 2π · 6.8 GHz).

## Momentum kick

The velocity kick of a two-photon pulse is ħ k_eff / m per photon momentum, with the larger mass m (1 + ħ ω / (m c²)) for an atom in the excited state. It does not depend on the Doppler tuning (see [Doppler tuning](#doppler-tuning)). Higher order relativistic corrections are not included.

A single photon pulse transfers the momentum of the light, ħ k_i for the photon that changes the internal state and ħ k for each LMT pair. The momentum m v of the atom is conserved while its mass changes from m to m' (m (1 + ħ ω / (m c²)) in the excited state): v' = (m v + ħ k_i) / m'. For an atom that moves with the reference velocity of the pulse, the Doppler shift of k_i and the change of the mass cancel to first order, and the kick is ħ k / m'.

## Finite speed of light

With `include_FSL_contribution = True`, the light travels on the rays z = z_laser ± c t. PHASE finds the moment each pulse reaches each arm as the root of a quadratic equation. During the light travel time, the atom moves with the accelerations at the start, in the middle and at the end of its path, so its motion is exact in a homogeneous field and accurate to 1e-43 m over 200 m of light path in the Earth's gravity gradient. The photon meets the atom at the point where PHASE places it. The two arms interact with the same pulse at different times. For two-photon pulses, laser 1 travels from the upper laser down to the mirror and back up to the atoms, and laser 2 from the upper laser straight down to them.

For a Bragg MZI, this changes the measured g to g (1 - 3 (g T - v) / c), which the tutorial reproduces (section 3).

With the finite speed of light, PHASE splits a pulse with n > 1 photon momenta (LMT) into n pulses with one photon momentum each, so that every photon travels from its laser to the atoms: n first-order Bragg pulses, or single photon pulses with alternating light directions. A single photon pulse that kicks two arms in g in opposite directions (the mirror pulse of a clock MZI with an even n) takes n + 1 split pulses, since absorption kicks along the light. The split pulses are emitted one `duration` of the `LightPulse` (default 1 µs) apart, plus baseline / c when the light direction flips, so that each one reaches every atom after the previous one. On average, they come (n - 1) δ / 2 later: for a Bragg MZI, the measured g changes by - g (n - 1) δ (3 g T + (n + 1) v_1) / (2 T c), with the duration δ and the recoil velocity v_1 = ħ k_eff / m of one photon momentum. For a single photon clock MZI with an odd n, the photon travel times of one photon per pulse remain (the others alternate between both lasers), and it measures g (1 - x / n) with x = s (g T - v₀) / c. With an even n, they cancel within each pulse, and the n + 1 split pulses of the mirror change g by (v₀ + s v_rec / 2 - g T) δ' / T² (δ' = δ + baseline / c), see [Defining an interferometer](Defining-an-Interferometer#pulse-types-and-k-vectors). For single photon LMT, each photon crosses the baseline between the ensembles of a gradiometer, so the gravitational wave response grows with n, as in the formula of the [gravitational wave paper](Publications). Without the finite speed of light, the n photon momenta are imprinted in a single instant, see [Defining an interferometer](Defining-an-Interferometer#pulse-types-and-k-vectors).

## Doppler tuning

In an experiment, the lasers are tuned from pulse to pulse to stay on resonance with the falling atoms. In PHASE, each laser runs on its fixed frequency and is tuned only right at the emission of a pulse. `include_Doppler_effect = True` switches this tuning on. It acts on single photon pulses only.

### Single photon pulses

A pulse comes from one laser with one frequency, so all arms and both ensembles of a gradiometer share it. PHASE tunes pulse i to the reference velocity v_i = v_0 - g t_i at the nominal pulse time t_i: the light has the wave number k_i = k (1 + s v_i / c), with s = +1 for light travelling up and -1 for light travelling down. This uses the homogeneous g plus `add_gravity`, leaves out the recoils, and adds the relaunches of the earlier pulses (mean of both arms). From pulse to pulse, the frequency changes by k g T (chirp). The arms move with other velocities (by the recoil, the gravity gradient and the light travel time), so the laser is not exactly resonant with them, as in an experiment. The tuned k_i enters the [laser phase](#laser-phase) and the [momentum kick](#momentum-kick). Without `include_Doppler_effect`, k_i = k.

### Two-photon pulses

The laser phase does not see the tuning. Up to its emission, each laser has accumulated its phase with the fixed frequency ω_j = k_j c, and the tuning at the emission acts for no time. The light carries this phase to the atoms, so a pulse imprints the phase of each untuned laser at its own emission (see [Laser phase](#laser-phase)), with k_1 and k_2 as given in the `LightPulse`. Bragg and Raman interferometers therefore give the same phase with and without `include_Doppler_effect`.

These are the fixed laser frequencies of Dimopoulos et al., Phys. Rev. D 78, 042003 (2008), [10.1103/PhysRevD.78.042003](https://doi.org/10.1103/PhysRevD.78.042003), who keep the frequencies the same for all pulses and note that an experiment has to tune them. The tuning would also change the momentum of the two photons by ħ (k_1 - k_2) v_i / c, which is zero for Bragg pulses. PHASE leaves this out: the kick is ħ k_eff / m.

A phase continuous chirp, as in a gravimeter, is not modelled. There, the chirp rate compensates the gravity signal -k_eff g T² (Kasevich and Chu, Appl. Phys. B 54, 321 (1992), [10.1007/BF00325375](https://doi.org/10.1007/BF00325375)), and the finite speed of light terms of the order v / c depend on the chirp of each beam (Tan et al., Phys. Rev. A 94, 013612 (2016), [10.1103/PhysRevA.94.013612](https://doi.org/10.1103/PhysRevA.94.013612)).

Up to PHASE 0.2.0, the laser phase of a two-photon pulse was that of tuned lasers, as in Werner et al., Phys. Rev. D 109, 022008 (2024), [10.1103/PhysRevD.109.022008](https://doi.org/10.1103/PhysRevD.109.022008), Eqs. (34) and (D10): a plane wave with the tuned frequency and wave number for each pulse, with its phase fixed at the mirror. With `include_Doppler_effect = True`, this changed the phase of a Bragg MZI with T = 1 s by 5e-7 rad (launched with v_0 = g T) and, with the finite speed of light, that of a Raman MZI with a resonant pair of beams (k_1 - k_2 = ω_0 / c) by 1.4e-4 rad (v_0 = 0, mirror 30 m below the launch height). The size depends on the launch velocity and, for the resonant pair, on the height of the mirror. The laser phase of an atom in the excited state also contained its larger mass (3e-8 rad for a Raman MZI with T = 1 s).

## Gravitational field

The field along the vertical axis is

g(z) = g - Γ z   (model `"constant gradient"`, Γ = 0 for `"homogeneous"`)

plus the optional contributions:

- `add_gravity`: a constant extra acceleration, e.g. the tides,
- tungsten test masses at `tungsten_positions`,
- gravity gradient noise (`GGN_noise`).

The trajectories are integrated in steps of length dt with the velocity Verlet method: z → z' = z + v dt - g(z) dt² / 2 and v → v - (g(z) + g(z')) dt / 2, with the height z' at the end of the step. In a homogeneous field this is exact, otherwise second order in dt, and the phase inherits this second order error (see [Accuracy and validation](Accuracy-and-Validation#time-step)). Up to PHASE 0.2.0, the velocity used only g(z'), which was first order in dt. The gravity gradient noise enters only the potential, not the trajectories, i.e. to first order in the noise.

## Gravitational waves

A `GravWave` has the strain h(t) = h sin(2π f t + φ₀). It stretches the baseline: when PHASE computes the travel time of a pulse, the heights of both lasers and of the atom are scaled by (1 + h(t) / 2). This changes the arrival times of the light. The effect needs `include_FSL_contribution = True`.

**Single photon pulses.** The atom keeps the photon energy until the next pulse, so the arrival times change the time in the excited state. The signal is in the propagation phase.

**Two-photon pulses.** The atom gives the photon energy back to laser 2 at once and keeps only ħ (ω_1 - ω_2). The signal is in the laser phase instead: the wave stretches the delay of laser 2 to 2 (z - z_mirror) (1 + h / 2) / c, and with it the phase of laser 2 at its emission (see [Laser phase](#laser-phase)). Each pulse measures the stretched height of the atom above the mirror. To leading order, a single interferometer responds with (k_eff / 2) Σ n_i (z_i - z_mirror) h(t_i), with the mean height z_i of both arms at pulse i, so its response depends on the position of the mirror. In a gradiometer, the mirror cancels: with the distance L between the ensembles, the response is (k_eff L / 2) Σ n_i h(t_i), i.e. 2 k_eff h L for a Mach-Zehnder interferometer on resonance (f = 1 / (2T), strain maximal at the pulses), as for single photon pulses.

For Raman pulses with k_1 ≠ k_2, the atom is excited when laser 1 arrives, after the way via the mirror. The propagation phase then carries the share (k_1 - k_2) / k_eff of the signal (8.8e-6 for the 6.8 GHz transition of Rubidium). A single interferometer also responds with (k_1 - k_2) B / 2 · Σ n_i h(t_i), with the baseline B between the upper laser and the mirror. This term cancels in a gradiometer.

**Limit of the model.** PHASE takes the strain at the emission time of each pulse and keeps it for the whole light path. The exact light travel time contains the mean strain along the path instead, i.e. to first order the strain at the time when the light is in the middle of the path. For a gradiometer with the distance L between the ensembles, the response of PHASE therefore lacks the time shift L / 2c (plus the light travel time from the laser to the first ensemble) and the factor sinc(ω L / 2c) of Eq. (8) of Graham et al. 2016, [10.1103/PhysRevD.94.104022](https://doi.org/10.1103/PhysRevD.94.104022), and of Eq. (38) of the [gravitational wave paper](Publications). The missing part has the relative size ω L / 2c and is in quadrature to the response (7e-7 for L = 69 m and f = 1 Hz); the amplitude is wrong only to second order. The model holds for ω L / c ≪ 1: it covers terrestrial detectors, but not space baselines, where ω L / c can be of order 1.

Up to PHASE 0.2.0, the laser phase of two-photon pulses used the height above the mirror without the wave, and Bragg and Raman gradiometers responded with only 1e-11 of 2 k_eff h L.

## Coordinates

Heights z point upwards. g, Γ and `clock_frequency` refer to z = 0: an atom in the excited state at the height z sees the redshifted transition frequency. The [README](https://github.com/MichaelWernerPhysics/PHASE#conventions) lists all conventions.

## What is not modelled

- Open interferometers, such as a Ramsey sequence or a Mach-Zehnder interferometer with unequal pulse separations: the Doppler tuning and the detuning of a pulse start with zero phase at each emission, and PHASE computes the phase of a single pair of trajectories, while the phase of an open interferometer depends on the initial velocity (k v_0 (T_2 - T_1) for a Mach-Zehnder interferometer), which washes out the contrast of a thermal cloud.
- Rotations (Sagnac and Coriolis terms), the Eötvös effect, transverse motion and wavefront aberrations: PHASE is one-dimensional. Planned with trajectories in three dimensions.
- Finite pulse durations, Rabi dynamics, populations and contrast: PHASE returns phases only. Planned: box pulses first, then arbitrary pulse shapes.
- Mirror jitter in single photon pulses.
- Phase continuous frequency chirps of Bragg and Raman beams, as in gravimeters, see [Doppler tuning](#doppler-tuning).

Details are in the [README](https://github.com/MichaelWernerPhysics/PHASE#known-limitations), the planned work on the [roadmap](Home#roadmap).
