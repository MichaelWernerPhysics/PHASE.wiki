`numerical_phases` is the main entry point. It takes an [`Interferometer`](Defining-an-Interferometer) and the launch conditions of the atoms and returns the phase contributions and both trajectories.

```python
from phase import mach_zehnder, numerical_phases

mzi = mach_zehnder(T = 1, k_vector = [k_eff / 2, k_eff / 2])
phases = numerical_phases(interferometer = mzi, initial_height = 0, initial_velocity = 10)

propagation, separation, laser, upper_arm, lower_arm = phases
total = propagation + separation + laser
```

## Return value

A list with five entries:

| Index | Content |
| --- | --- |
| 0 | Propagation phase in rad (`Decimal`) |
| 1 | Separation phase in rad |
| 2 | Laser (kick) phase in rad, including laser phase noise and mirror jitter |
| 3 | Trajectory of the upper arm: a list of `[height, time step, internal state]` |
| 4 | Trajectory of the lower arm |

Each trajectory entry holds the height at the end of a time step, the length of the step and the internal state during it. Both arms start at the launch height. The tutorial (section 1b) shows how to plot them; `plot_trajectories` plots them in one call (see [Plotting the trajectories](#plotting-the-trajectories)).

The trajectories are mainly a debugging aid: they show whether a new geometry does what you intended, e.g. whether the arms separate and recombine and when they change their internal state. For the physics, use the phases 0 to 2.

Both arms have to stay between the lower laser (or the retro-reflection mirror) and the upper laser until the detection. If an atom leaves this space, the light cannot reach it and the phase has no meaning: `numerical_phases` raises an `AtomOutsideBaselineError`, with and without the finite speed of light. It is a `ValueError`, and you can catch it in a parameter scan:

```python
from phase import AtomOutsideBaselineError

try:
    phases = numerical_phases(interferometer = mzi, initial_height = 0, initial_velocity = v0)
except AtomOutsideBaselineError:
    phases = None            # This launch does not fit into the baseline
```

## Options of `numerical_phases`

### Launch

| Parameter | Default | Meaning |
| --- | --- | --- |
| `initial_height` | required | Height of the atoms in m at t = 0 |
| `initial_velocity` | required | Velocity in m/s at t = 0, positive upwards |

With the finite speed of light, t = 0 is the moment the first pulse leaves the laser. The atoms move on while the light travels to them.

### Gravity

| Parameter | Default | Meaning |
| --- | --- | --- |
| `gravity_model` | `"homogeneous"` | Model of the field for the potential (propagation phase) and the trajectories: `"homogeneous"` or `"constant gradient"` (not case-sensitive) |
| `trajectory_gravity_model` | `None` | Model of the field for the trajectories only, if it differs. `None` means the same as `gravity_model` |
| `g` | 9.80665 m/s² | Gravitational acceleration at z = 0, pointing downwards |
| `gravity_gradient` | 3.086e-6 1/s² | Γ in g(z) = g - Γ z, used by `"constant gradient"` |
| `add_gravity` | `None` | Additional constant acceleration in m/s², e.g. tides. Positive values increase g |

Usually the potential and the trajectories use the same model, so `gravity_model` is enough. `gravity_model = "constant gradient", trajectory_gravity_model = "homogeneous"` evaluates the gradient along the unperturbed trajectories.

Earlier versions called the parameters `ideal_potential` and `ideal_trajectory`. The old names still work with a `DeprecationWarning` and give the same results as before. They will be removed in version 1.0.

### Light

| Parameter | Default | Meaning |
| --- | --- | --- |
| `include_FSL_contribution` | `True` | Resolve the travel time of every pulse to each arm |
| `include_Doppler_effect` | `True` | Doppler tuning of single photon pulses (laser frequency and kick). Two-photon pulses do not depend on it, see [Physics model](Physics-Model#doppler-tuning) |
| `include_internal_state_changes` | `False` | Rest energy, mass defect and redshift of the excited state. Required for single photon transitions with the finite speed of light |

Gravitational waves act through the light travel time, so they need `include_FSL_contribution = True`.

### Timing and numerics

| Parameter | Default | Meaning |
| --- | --- | --- |
| `detection_time` | 0 | Propagation after the last pulse in s, counted from the interaction of the later arm with the last pulse. The earlier arm catches up, both arms end at the same time |
| `absolute_time_offset` | 0 | Start time of the sequence in s, for time-dependent signals (gravitational waves, noise) |
| `time_discretization` | 1000 | Time steps per pulse separation, see [Accuracy and validation](Accuracy-and-Validation) |

### Signals and noise

Details are in [Signals and noise](Signals-and-Noise).

| Parameter | Default | Meaning |
| --- | --- | --- |
| `gw` | `zeroGW` | Gravitational wave, a `GravWave` |
| `random_phases_laser_noise` | `None` | One random phase per line of the laser phase noise. Used if `"Laser Phase"` is in `interferometer.noise`. For two-photon pulses: laser 1 (retro-reflected beam) |
| `random_phases_laser_noise_2` | `None` | Two-photon pulses: the random phases of laser 2 (direct beam), needed with `random_phases_laser_noise` |
| `random_phases_mirror_jitter` | `None` | One random phase per line of the mirror vibrations. Used if `"Mirror Jitter"` is in `interferometer.noise` |
| `GGN_noise` | `None` | Gravity gradient noise, a `GGN_Noise_Model` |
| `z_offset` | 10.0 | Height of the surface in m for the GGN model `"underground"` |
| `test_mass` | `None` | Tungsten test mass, a `TestMass` |
| `tungsten_positions` | `None` | Heights of the test masses in m (a number or a list) |

Earlier versions had the options `only_tungsten` and `print_trajectory`. Both are still accepted with a `DeprecationWarning` and will be removed in version 1.0:

- `print_trajectory` no longer has an effect. Use `plot_trajectories` (see [Plotting the trajectories](#plotting-the-trajectories)).
- `only_tungsten = False` was the default and changes nothing. `only_tungsten = True` raises a `ValueError`: the signal of a test mass is the phase with the test mass minus the phase without it (see [Signals and noise](Signals-and-Noise#test-masses)).

## Plotting the trajectories

`plot_trajectories` takes the same arguments as `numerical_phases`, computes both arms and plots their height over the time since the start of the sequence (upper arm black, lower arm red):

```python
from phase import plot_trajectories

plot_trajectories(interferometer = mzi, initial_height = 0, initial_velocity = 10)
```

It opens the plot window and returns the matplotlib figure. With `show = False` it only builds the figure, e.g. to add to it or to save it:

```python
figure = plot_trajectories(interferometer = mzi, initial_height = 0, initial_velocity = 10, show = False)
figure.savefig("trajectories.png")
```

## Working with differences

The absolute phases are large: a two-photon MZI of Rubidium (k_eff = 4π / 780 nm) with T = 1 s has a laser phase of -1.6e8 rad. Most questions are about a small part of it. Compute it as a difference of two runs that differ only in that effect:

```python
settings = dict(interferometer = mzi, initial_height = 0, initial_velocity = 10)
reference = total(numerical_phases(**settings))
with_tide = total(numerical_phases(add_gravity = 1e-6, **settings))
tidal_phase = with_tide - reference
```

With 45 significant digits, such differences stay accurate far below the size of the total phase. The tutorial uses this pattern throughout.

## Wrappers

All wrappers call `numerical_phases`, take the same options and return a single number. Their launch parameters are called `init_height` and `init_velocity`.

| Function | Returns |
| --- | --- |
| `num_phase_with_origin(interferometer, init_height, init_velocity, phase_output = "All", ...)` | One contribution: `"All"` (total), `"Propagation"`, `"Separation"`, `"Kick"`, or a trajectory (`"Upper"`, `"Lower"`) |
| `numerical_differential_interferometer(interferometer_1, interferometer_2, init_height, init_velocity, ...)` | φ(interferometer_1) - φ(interferometer_2), both launched in the same way. Both need the same lasers (`lower_laser_height`, `baseline`) |
| `numerical_same_interferometer_height_difference(interferometer, height_delta, init_height, init_velocity, ...)` | Gradiometer: φ(z₀) - φ(z₀ + Δz), i.e. lower minus upper interferometer |

The differential wrappers pass `time_discretization` on, so the convergence can be checked for them as well.

### Gradiometer

```python
from decimal import Decimal
from phase import numerical_same_interferometer_height_difference

differential = numerical_same_interferometer_height_difference(
    interferometer = mzi,
    height_delta = Decimal(5),
    init_height = Decimal(0),
    init_velocity = Decimal(10),
    gravity_model = "constant gradient",
    include_FSL_contribution = False,
    include_Doppler_effect = False,
)
# Close to -k_eff Γ T² Δz. g cancels in the difference.
```

## Inputs: `Decimal`, float or int

All numbers can be given as `int`, `float` or `Decimal`, and PHASE converts them to `Decimal`. A float carries its binary rounding error into the calculation: `Decimal(0.1)` is 0.1000000000000000055511151231… Pass `Decimal("0.1")` if the last digits matter.
