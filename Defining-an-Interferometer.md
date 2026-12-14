An `Interferometer` is a sequence of P laser pulses. Between the pulses, each of the two arms is in a definite momentum state and internal state. PHASE describes both arms by lists over the **segments**: before the first pulse, between consecutive pulses and after the last pulse. That makes P + 1 segments.

## The Mach-Zehnder interferometer, written out

A beam splitter at t = 0, a mirror at T and a beam splitter at 2T:

| Segment | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Time | before t = 0 | 0 to T | T to 2T | after 2T |
| `upper_momentum` | 0 | 1 | 0 | 0 |
| `lower_momentum` | 0 | 0 | 1 | 0 |

The upper arm is kicked by the first pulse and stopped by the second; the lower arm is kicked by the second and stopped by the third. Momenta are integers in units of the photon momentum ħ k_eff, and the momentum transfer of pulse i to an arm is `momentum[i + 1] - momentum[i]`. Positive values point upwards.

```python
from decimal import Decimal
import scipy.constants as scp
from phase import Interferometer, LightPulse

k_eff = Decimal(4 * scp.pi / 780e-9)       # Rb-87, two photons at 780 nm

mzi = Interferometer(
    name = "MZI",
    time_intervals = [1, 1],                # P - 1 = 2 pulse separations in s
    upper_momentum = [0, 1, 0, 0],          # P + 1 = 4 segments
    lower_momentum = [0, 0, 1, 0],
    upper_internal_state = ["g"] * 4,
    lower_internal_state = ["g"] * 4,
    pulses = [LightPulse(type = "Bragg", k_vector = [k_eff / 2, k_eff / 2]) for pulse in range(3)],  # P = 3 pulses
)
```

This is what `mach_zehnder(T = 1, k_vector = [k_eff / 2, k_eff / 2])` returns.

## Parameters

| Parameter | Entries | Meaning |
| --- | --- | --- |
| `name` | | Label, used in error messages |
| `time_intervals` | P - 1 | Time between consecutive pulses in s. The time after the last pulse is the `detection_time` of `numerical_phases` |
| `upper_momentum`, `lower_momentum` | P + 1 | Momentum of each arm per segment, in units of ħ k_eff |
| `upper_internal_state`, `lower_internal_state` | P + 1 | `"g"` (ground) or `"e"` (excited) per segment |
| `pulses` | P | One `LightPulse` per pulse, see below |
| `nucleon_number` | | Mass of the atom in proton masses, default 87 (Rb-87) |
| `noise` | | `None`, or a list with `"Laser Phase"` and/or `"Mirror Jitter"`, see [Signals and noise](Signals-and-Noise) |
| `clock_frequency` | | Angular frequency of the transition g to e in rad/s. Default 2π × 6.8 GHz (Rb-87 hyperfine splitting) |
| `lower_laser_height` | | Height of the lower laser, or of the retro-reflection mirror for two-photon pulses, in m. Default -1 |
| `baseline` | | Distance from the lower to the upper laser in m. Default 12. The upper laser sits at `upper_laser_height = lower_laser_height + baseline` |
| `upper_relaunches`, `lower_relaunches` | | Optional velocity kicks in m/s, see below |

## Pulse types and k-vectors

Each pulse is a `LightPulse(type, k_vector, direction = None, detuning = 0)`:

| Parameter | Meaning |
| --- | --- |
| `type` | `"Single_Photon"` (e.g. a clock transition), `"Bragg"` (two photons, the internal state stays) or `"Raman"` (two photons, the internal state changes) |
| `k_vector` | Required. A number for single photon pulses, `[k_1, k_2]` for Bragg and Raman pulses, in 1/m |
| `direction` | `"Up"` or `"Down"` for single photon pulses, `None` for Bragg and Raman pulses |
| `detuning` | Dimensionless detuning δ, see below. Default 0 |

**Two-photon pulses** (`"Bragg"` and `"Raman"`) need the k-vectors of both beams, `k_vector = [k_1, k_2]`, with k_eff = k_1 + k_2. The light comes from the upper laser, is reflected at the mirror at `lower_laser_height`, and the pulse reaches the atoms with the reflected beam. `k_1` is the retro-reflected beam, which also carries the mirror jitter. For a Raman transition with two beams of nearly equal wavelength, `[k_eff / 2, k_eff / 2]` is a good choice. Bragg pulses keep the internal state of both arms, Raman pulses change it in at least one arm.

**Single photon pulses** (`"Single_Photon"`) take a single k-vector. With the finite speed of light (the default of `numerical_phases`), every single photon pulse needs its light `direction`:

- `"Up"`: emitted by the lower laser at `lower_laser_height`.
- `"Down"`: emitted by the upper laser at `upper_laser_height`.

This is the direction of the light, not of the kick. Absorption (g to e) kicks the atom along the light, stimulated emission (e to g) against it. The `Interferometer` checks the directions against the momentum transfer and the state change of each pulse.

For single photon transitions with the finite speed of light, the photon energy has to match the internal energy, k c = `clock_frequency` (checked to 1e-9), and `numerical_phases` needs `include_internal_state_changes = True`.

The momentum lists count photon momenta ħ k_eff. Hence all pulses need the same k_eff, and all Bragg and Raman pulses the same beams `[k_1, k_2]`. Different k-vectors per pulse are not supported yet.

**Large momentum transfer** is modelled as an instantaneous kick of n photon momenta. In a single photon pulse with n > 1, one photon changes the internal state and the other n - 1 are treated as pairs of counter-propagating photons, so the interferometer measures n k g T² in total.

## Internal states

`"g"` and `"e"` matter when `numerical_phases` is called with `include_internal_state_changes = True`. The excited state then carries the internal energy ħ `clock_frequency`: its rest mass is larger by ħ ω / c², it accumulates the phase -ω t, and it sees the gravitational redshift. See [Physics model](Physics-Model).

## Detunings

The `detuning` δ of a `LightPulse` scales the momentum transfer of its pulse by (1 + δ), for both arms. It changes the kick velocity and the laser phase of that pulse, as for a pulse with the wave number k_eff (1 + δ). Pulses without momentum transfer to an arm are not affected.

## Relaunches

`upper_relaunches[i]` (and `lower_relaunches[i]`) is a velocity in m/s that is added to the arm at pulse i, on top of the photon kick. PHASE reads the entries 0 to P - 2; the last pulse gets no relaunch. The lists are not checked for their length yet.

All of this has to keep the atoms between the lasers until the detection, otherwise `numerical_phases` raises an `AtomOutsideBaselineError`, see [Computing phases](Computing-Phases#return-value).

## Ready-made geometries

[`phase.geometries`](https://github.com/MichaelWernerPhysics/PHASE/blob/main/src/phase/geometries.py) contains two builders:

- `mach_zehnder(T, k_vector, n = 1, interaction_type = "Two_Photon", clock = False, direction = "Up", ...)`: the three-pulse MZI with n photon momenta per pulse. With `clock = True`, the kicked arm is in the excited state between the pulses: a clock interferometer for `interaction_type = "Single_Photon"`. `interaction_type = "Two_Photon"` gives Bragg pulses, or Raman pulses with `clock = True`.
- `create_MZI(time, diamonds, N_LMT, k_eff, ..., direction = "Up")`: Q diamonds in a row with `N_LMT` photon momenta per pulse, driven by single photon pulses. It sets `clock_frequency = k_eff c`. With `direction = "Up"`, the light comes from the lower laser; with `"Down"`, it comes from the upper laser and the momentum transfers point down. The geometry of the [gravitational wave paper](Publications), with the laser at the top, corresponds to `"Down"`. For its Fig. 3, both directions give the same magnitude of the gravitational wave response.

## A custom geometry: the butterfly

Four two-photon pulses at 0, T, 3T and 4T. The arms cross at 2T and close at 4T. To first order, the butterfly does not respond to a constant acceleration. With T = 0.5 s and the launch velocity 2 g T, the atoms rise to 4.9 m and stay inside the default baseline.

```python
butterfly = Interferometer(
    name = "Butterfly",
    time_intervals = [0.5, 1, 0.5],
    upper_momentum = [0, 1, 0, 1, 0],
    lower_momentum = [0, 0, 1, 0, 0],
    upper_internal_state = ["g"] * 5,
    lower_internal_state = ["g"] * 5,
    pulses = [LightPulse(type = "Bragg", k_vector = [k_eff / 2, k_eff / 2]) for pulse in range(4)],
)
phases = numerical_phases(interferometer = butterfly, initial_height = 0, initial_velocity = 2 * DEFAULT_G * Decimal("0.5"),
                          include_FSL_contribution = False, include_Doppler_effect = False)
```

Without the finite speed of light, the phase vanishes in the homogeneous field (-6e-32 rad with 1000 steps), see [Accuracy and validation](Accuracy-and-Validation#time-step).

The butterfly is blind to g, but not to the light travel time: each pulse reaches the atoms later the higher they are. With `include_FSL_contribution = True` and `include_Doppler_effect = False`, this gives -6 k_eff g² T³ / c = -3.876 rad. With the default options, PHASE gives -3.869 rad.

## What is checked

When you create a `LightPulse`:

- the type,
- `k_vector` is `[k_1, k_2]` for Bragg and Raman pulses and a number for single photon pulses,
- the direction is `"Up"` or `"Down"` (upper or lower case), or `None`, which Bragg and Raman pulses need.

When you create an `Interferometer`:

- the list lengths (P + 1 and P - 1 entries),
- the baseline is positive,
- Bragg pulses keep the internal state, Raman pulses change it,
- the light directions match the momentum transfer and the state changes.

When you call `numerical_phases`, it checks that all pulses have the same k_eff and all Bragg and Raman pulses the same beams. With the finite speed of light, it also checks the single photon pulses: a light direction for every pulse, momentum transfer with every state change, `include_internal_state_changes = True` and k c = `clock_frequency`. In every calculation, it checks that both arms stay between the lasers and that the random phases of the noise models have one entry per line.
