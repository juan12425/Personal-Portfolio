# Orbital Mechanics Project

This project contains Python and MATLAB implementations for studying two-body orbital motion. The Python implementation calculates and plots circular, elliptical, parabolic, and hyperbolic trajectories using classical orbital elements. The MATLAB implementation numerically integrates the two-body equations and demonstrates motion in inertial and relative reference frames.

## Project Structure

```text
Orbital_Project/
|-- Orbital_project_python/
|   |-- main.py
|   |-- orbit_calculation_class.py
|   `-- case_analysis/
|       |-- elliptical_study_v1.json
|       `-- hyperbolic_study_v1.json
|-- orbit_calculation/
    |-- Planet.m
    |-- numerical_two_body_solver.m
    |-- numeric_elliptical_orbit_case_1.m
    |-- numeric_hyperbolic_trajectory_sample.m
    `-- Figure_1.png
|-- photos_case_studies/
    |-- elliptical_nummeric.png
    |-- elliptical_analytical.png
    |-- hyperbolic_numeric.png
    `-- hyperbolic_analytical.png
```

## Features

- Gravitational parameter calculation:
  `mu = G * (m1 + m2)`
- Circular, elliptical, parabolic, and hyperbolic orbit classes
- Elliptical mean and eccentric anomaly calculations with Newton-Raphson iteration
- Hyperbolic mean and eccentric anomaly calculations
- Two-dimensional orbit plots in Python
- MATLAB numerical integration with `ode45`
- Inertial-frame and mass-relative-frame two-body formulations
- Planet mass ratios for the solar-system planets
- Example elliptical and hyperbolic study data in JSON format

The parabolic orbit implementation has eccentricity `1`, accepts the periapsis velocity `vp`, and calculates the periapsis radius as `rp = 2 * mu / vp^2`. It also calculates the parabolic anomaly and true anomaly for a requested time.

## Python Requirements

- Python 3.9 or newer
- `numpy`
- `matplotlib`

Install the Python dependencies:

```powershell
py -m pip install numpy matplotlib
```

## Run the Python Examples

Run the script from the project root so that the JSON paths are resolved correctly:

```powershell
py .\Orbital_project_python\main.py
```

The script loads the study cases from `case_analysis`, prints the calculated orbit parameters, and opens Matplotlib plots for the elliptical and hyperbolic examples.

## Python Case Data

### Elliptical case

[`elliptical_study_v1.json`](./Orbital_project_python/case_analysis/elliptical_study_v1.json) uses:

- `eccentricity`
- `m1`
- `m2`
- `semi_major_axis`
- `time`

| Parameter | Numerical value |
| --- | ---: |
| Eccentricity | 0.85616 |
| Primary mass (`m1`) | 1000 kg |
| Secondary mass (`m2`) | 1e27 kg |
| Semi-major axis | 3,232,471.7788 m |
| Time | 0 s |

### Hyperbolic case

[`hyperbolic_study_v1.json`](./Orbital_project_python/case_analysis/hyperbolic_study_v1.json) uses:

- `eccentricity`
- `m1`
- `m2`
- `rp` - periapsis radius
- `vp` - velocity at periapsis
- `time`

| Parameter | Numerical value |
| --- | ---: |
| Eccentricity | 1.05 |
| Primary mass (`m1`) | 10 kg |
| Secondary mass (`m2`) | 5.974e24 kg |
| Periapsis radius (`rp`) | 7,500,000 m |
| Velocity at periapsis (`vp`) | 10,311 m/s |
| Time | 2055.7 s |

SI units are used throughout the examples:

- Mass: kilograms
- Distance: meters
- Time: seconds
- Velocity: meters per second
- Gravitational parameter: meters cubed per second squared

### Calculated Python results

Using the included JSON values, the example scripts calculate:

| Example | Gravitational parameter (`mu`) | Angular momentum | Position/time result |
| --- | ---: | ---: | --- |
| Elliptical | 6.6743e16 m^3/s^2 | 240,003,610,301.68893 m^2/s | Radius 464,958.7407 m at 0 s; orbital period 141.3446 s |
| Hyperbolic | 3.98722682e14 m^3/s^2 | 77,332,500,000 m^2/s | Radius 15,934,364.156 m and true anomaly 93.2059 degrees at 2055.7 s |

### Numerical and analytical case studies

The analytical Python results were calibrated against the numerical two-body simulations.

#### Elliptical orbit

For the elliptical case, the eccentricity was obtained from the numerical simulation by analyzing the extreme values of the trajectory: the semi-major axis and the focus distance. Using these values in the Python analytical model produced a near-perfect analytical graph.

The analytical ellipse is flipped relative to the numerical result. This difference is a point of perspective: the two plots use an opposite orientation in the coordinate frame, while the orbital shape and dimensions agree.

**Numerical simulation**

![Elliptical numerical case study](./photos_case_studies/elliptical_nummeric.png)

**Analytical Python solution**

![Elliptical analytical case study](./photos_case_studies/elliptical_analytical.png)

#### Hyperbolic trajectory

For the hyperbolic case, the analytical problem was matched to the numerical result by analyzing the numerically calculated position at a true anomaly of 90 degrees, where `x = 0`. The eccentricity was then adjusted through manual iteration in the Python program until the analytical hyperbolic graph correctly matched the expected 90-degree position.

**Numerical simulation**

![Hyperbolic numerical case study](./photos_case_studies/hyperbolic_numeric.png)

**Analytical Python solution**

![Hyperbolic analytical case study](./photos_case_studies/hyperbolic_analytical.png)

## MATLAB Requirements

- MATLAB
- The built-in `ode45` solver
- The MATLAB plot functions and `ode45` toolbox support included with standard MATLAB installations

## Run the MATLAB Examples

Open MATLAB, change its working directory to the repository root, and add the MATLAB source directory to the MATLAB path:

```matlab
addpath(fullfile(pwd, 'orbit_calculation'));
```

Run an example script:

```matlab
numeric_elliptical_orbit_case_1
```

Or run the hyperbolic example:

```matlab
numeric_hyperbolic_trajectory_sample
```

`numeric_elliptical_orbit_case_1.m` and `numeric_hyperbolic_trajectory_sample.m` call `numerical_two_body_solver.m`. The solver supports:

- `option == 1`: inertial-frame motion for both bodies
- `option == 2`: relative motion of body 2 with respect to body 1

The scripts use `ode45` with:

- Relative tolerance: `1e-9`
- Absolute tolerance: `1e-11`

### MATLAB example values

The elliptical example uses `m1 = 1000 kg`, `m2 = 1e27 kg`, initial relative position `(6000e3, 0, 0) m`, initial relative velocity `(0, 40e3, 0) m/s`, and time span `[0, 480] s`.

The hyperbolic example uses `m1 = 10 kg`, `m2 = 5.974e24 kg`, initial relative position `(7500e3, 0, 0) m`, and time span `[0, 10000] s`. Its initial velocity is set to `1.1` times the local escape velocity, making the example hyperbolic.

## Planet Mass Ratios

The MATLAB `Planet` class maps a planet name to a Sun-to-planet mass relation. For example:

```matlab
earth = Planet("Earth");
disp(earth.mass_relation);
```

Supported names are Mercury, Venus, Earth, Mars, Jupyter, Saturn, Uranus, and Neptune.

**Note:** "Jupyter" is the name used in the current implementation; it is a misspelling of Jupiter and is retained for compatibility with the existing code.
