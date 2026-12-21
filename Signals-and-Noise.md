Each signal or noise source is switched on by an argument of `numerical_phases`. To get its effect, compare with a run without it (see [Computing phases](Computing-Phases#working-with-differences)). The examples use

```python
settings = dict(interferometer = mzi, initial_height = 0, initial_velocity = 10)
reference = total(numerical_phases(**settings))
```

with `total(p) = p[0] + p[1] + p[2]`, as in the tutorial.

Signals of ultralight dark matter are planned, see the [roadmap](Home#roadmap).

## Gravitational waves

```python
from phase import GravWave

gw = GravWave(frequency = 0.5, strain = 1e-15)            # h(t) = h sin(2π f t + phase_offset), phase_offset = π/2 by default
response = total(numerical_phases(gw = gw, **settings)) - reference
```

The wave stretches the baseline and changes the light travel times (see [Physics model](Physics-Model#gravitational-waves)). It needs `include_FSL_contribution = True`, the default. `absolute_time_offset` moves the sequence along the wave. Single photon and two-photon pulses both respond. A single Bragg or Raman interferometer measures the stretched height of the atoms above the retro-reflection mirror, so its response depends on `lower_laser_height`; in a gradiometer, the mirror cancels. The response is linear in the strain: the tutorial finds the ratio 2.000000 for h = 2e-15 and 1e-15.

## Laser phase noise

White phase noise of the laser with a constant one-sided PSD in a frequency band, represented by sinusoids at the centres of equal-width bins (amplitude √(2 PSD Δf) per line) with random phases. The default is 1e-12 rad²/Hz (1 µrad/√Hz) from 0.1 Hz to 100 Hz with 1000 lines.

1. Set the spectrum (optional): `set_white_phase_noise(psd, min_frequency, max_frequency, number_of_lines)`. It changes the module-wide state, so call it before the calculation.
2. Add `"Laser Phase"` to `interferometer.noise`.
3. Pass one random phase per line as `random_phases_laser_noise`. Two-photon pulses need a second realization for laser 2, `random_phases_laser_noise_2`.

```python
import numpy as np
import phase.laser_phase_noise_model.laser_phase_noise_model as laser_noise
from phase import set_white_phase_noise

set_white_phase_noise(psd = 1e-12, min_frequency = 0.1, max_frequency = 100, number_of_lines = 1000)
mzi.noise = ["Laser Phase"]

rng = np.random.default_rng(seed = 1)
samples = []
for _ in range(100):
    random_phases = rng.uniform(0, 2 * np.pi, len(laser_noise.frequencies_and_noise)).tolist()
    samples.append(float(total(numerical_phases(random_phases_laser_noise = random_phases, **settings)) - reference))
print(f"phase noise: {np.std(samples):.2e} rad")
```

- The atom picks up the laser phase at the **emission** time of the pulse, since the light carries it.
- Two-photon pulses absorb from laser 1 (the retro-reflected beam) and emit into laser 2 (the direct beam), two independent lasers with the same PSD: each pulse imprints p (φ₁(t₁) - φ₂(t₂)). Laser 2 is emitted 2 (z_atom - z_mirror) / c after laser 1, so it needs its own random phases (`random_phases_laser_noise_2`), and a `ValueError` points out if they are missing.
- Read the number of lines through the module, `laser_noise.frequencies_and_noise`. `set_white_phase_noise` replaces this list, so a name imported with `from … import frequencies_and_noise` keeps the old one.
- `numerical_phases` checks that there is one phase per line and raises a `ValueError` otherwise. Random phases of a noise source that is not in `interferometer.noise` are ignored, with a warning.
- In a single photon gradiometer, both interferometers see the same pulses and the noise cancels in the difference (tutorial section 8, Graham et al. 2013, [10.1103/PhysRevLett.110.171102](https://doi.org/10.1103/PhysRevLett.110.171102)). In a two-photon gradiometer, the noise of laser 1 cancels, but laser 2 is emitted at different times for both ensembles (2 Δz / c apart), so its noise remains.

## Mirror jitter

Vibrations of the retro-reflection mirror, as white acceleration noise with a constant ASD. The default is 1e-8 m/s²/√Hz from 0.1 Hz to 100 Hz with 1000 lines. Each acceleration line a sin(2π f t + phase) displaces the mirror by -a sin(2π f t + phase) / (2π f)². The displacement x changes the path of the reflected beam by 2x, so the laser phase of the pulse changes by 2 k_1 x, with k_1 of the untuned laser (see [Physics model](Physics-Model#doppler-tuning)).

1. Set the spectrum (optional): `set_white_mirror_jitter(acceleration_asd, min_frequency, max_frequency, number_of_lines)`.
2. Add `"Mirror Jitter"` to `interferometer.noise`.
3. Pass one random phase per line as `random_phases_mirror_jitter`.

```python
import phase.gravitational_model.gravitational_model as gravitational_model

mzi.noise = ["Mirror Jitter"]
random_phases = rng.uniform(0, 2 * np.pi, len(gravitational_model.frequencies_and_amplitudes)).tolist()
jitter = total(numerical_phases(random_phases_mirror_jitter = random_phases, **settings)) - reference
```

Mirror jitter only enters two-photon pulses. The displacement is taken at the reflection time of laser 1, one baseline / c after its emission. This time and the wave number k_1 are the same for both arms and for both ensembles of a gradiometer, so a common mirror jitter cancels exactly in a two-photon gradiometer. Both noise sources can be combined: `noise = ["Laser Phase", "Mirror Jitter"]`.

## Gravity gradient noise

Seismic waves and density fluctuations of the atmosphere change the local gravitational potential. A `GGN_Noise_Model` describes one realization:

```python
from phase import GGN_Noise_Model

ggn = GGN_Noise_Model(type = "NHNM", frequencies = np.linspace(0.1, 1.0, 10), rng = 0, model = "seismic")
ggn_phase = total(numerical_phases(GGN_noise = ggn, **settings)) - reference
```

| `model` | Situation | `type` | Spectrum | Reference |
| --- | --- | --- | --- | --- |
| `"underground"` | Interferometer in a vertical shaft. The depth below the surface is `z_offset - z` (`z_offset` of `numerical_phases`, default 10 m) | `"NLNM"`, `"NHNM"` | Peterson New Low/High Noise Model (1e-5 Hz to 10 Hz), [10.3133/ofr93322](https://doi.org/10.3133/ofr93322) | Badurina et al., PRD 107, 055002 (2023), [10.1103/PhysRevD.107.055002](https://doi.org/10.1103/PhysRevD.107.055002) |
| `"seismic"` | Interferometer above ground, z is the height above the ground | `"NLNM"`, `"NHNM"` | as above | M. Reckermann et al., arXiv:2611.15874, [10.48550/arXiv.2611.15874](https://doi.org/10.48550/arXiv.2611.15874), App. A.3.1 |
| `"atmospheric"` | Infrasound in the atmosphere, z is the height above the ground | `"low"`, `"high"` | Bowman et al. (2005) pressure spectra (0.034 Hz to 5.7 Hz), [10.1029/2005GL022486](https://doi.org/10.1029/2005GL022486) | Carlton et al., PRD 111, 082003 (2025), [10.1103/PhysRevD.111.082003](https://doi.org/10.1103/PhysRevD.111.082003); M. Reckermann et al., [10.48550/arXiv.2611.15874](https://doi.org/10.48550/arXiv.2611.15874), App. A.3.2 |

- `frequencies`: the mode frequencies in Hz. Each mode carries the noise power of its neighbourhood (half the distance to the neighbouring frequencies). Outside the range of the spectrum, the amplitude is zero.
- `rng`: integer seed of the random mode phases. The same seed gives the same realization. Without a seed, the model draws one when it is created and keeps it.
- Two interferometers with the same `GGN_Noise_Model` see the same noise, as the two parts of a gradiometer do.
- The noise enters the potential, i.e. the propagation phase, but not the trajectories.
- The modes of a realization are computed once and reused at every time step: a T = 1 s MZI takes about 0.13 s with GGN.

The atmospheric model was implemented by Maike Reckermann (Leibniz University Hannover).

## Test masses

Tungsten source masses close to the trajectory of the atoms:

```python
from phase import StanfordMassSimplified, TestMass

test_mass = dict(test_mass = TestMass(experiment = StanfordMassSimplified(), radial_distance = 0.0), tungsten_positions = [4.0])
signal = total(numerical_phases(**test_mass, **settings)) - reference
```

| Class | Geometry |
| --- | --- |
| `StanfordMassSimplified(mean_radial_distance = 0.073, mass = 1.25)` | Thin ring of the given mass in kg and radius in m around the baseline |
| `StanfordMass(height = 0.03, inner_radius = 0.068, outer_radius = 0.078, final_integration_angle = 2.97)` | Ring segment of the given height and radii, over the angle 0 to `final_integration_angle` (2.97 rad = 170°) |

- `TestMass(experiment, radial_distance, mass_density = 19250)`: the radial distance of the mass from the baseline in m and the density in kg/m³, both used by `StanfordMass`. The simplified ring is centred on the baseline and only accepts `radial_distance = 0`.
- The gravitational constant is `scipy.constants.G` (CODATA).
- `tungsten_positions`: the heights of the masses in m. Several masses add up.
- The signal of a test mass is the difference of two runs, with and without the test mass, as above. Earlier versions had the option `only_tungsten = True`, which gave the signal in first order as the propagation phase of a single run. It has been removed and now raises a `ValueError`.
- PHASE tabulates the potential and the acceleration of a mass on 100 000 points from -10 m to 10 m around it and interpolates them (cubic). Outside this range, the table is extrapolated.
- Tables for the default geometries ship with PHASE. Other parameters create a new table on first use and store it in the cache directory: `PHASE_CACHE_DIR` if this environment variable is set, otherwise `~/Library/Caches/phase` (macOS), `%LOCALAPPDATA%\phase\Cache` (Windows) or `~/.cache/phase` (Linux). For `StanfordMass`, this evaluates a triple integral per point and takes about 15 minutes.
- The signal is local, but 1000 steps per pulse separation resolve it: -1.681805826e-3 rad with 1000 and with 2000 steps (tutorial section 9).

## Tides

The tidal acceleration of the Sun and the Moon for a location and a time span, from the astropy ephemerides:

```python
from datetime import datetime
from decimal import Decimal
from phase.classes import location
from phase.earth_moon_gravity_model import acceleration

hannover = location(starttime = datetime(2026, 3, 20), location_lon = 9.7, location_lat = 52.4, name = "Hannover", length = 24 * 3600, resolution = 3600)
tides = acceleration(hannover)                          # numpy array in m/s², one value per hour
tidal_phase = total(numerical_phases(add_gravity = Decimal(float(tides.max())), **settings)) - reference
```

- `acceleration(location)` returns the exact vertical tidal acceleration for a spherical Earth, in the convention of `add_gravity`: positive values increase g, so a body in the zenith gives a negative value. The series is mean-free, i.e. only the variation is returned.
- `potential`, `sun_potential` and `moon_potential` give the tidal potential (energy per mass).
- The tide is constant during one interferometer cycle. For a time series, run one calculation per sample.
- astropy may download Earth orientation data on first use.
- The tutorial imports `acceleration` as `tidal_acceleration`. The module also has a lower-level function `tidal_acceleration(mass, distance, altitude)` for a single body.
