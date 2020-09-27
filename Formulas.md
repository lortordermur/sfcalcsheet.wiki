## SFCalcSheet formula collection ##

This is an index of most formulas used internally by [SFCalcSheet](https://github.com/lortordermur/sfcalcsheet). If you find a mistake here, don’t hesitate and [file an issue](https://github.com/lortordermur/sfcalcsheet/issues).


### Star formulas ###

**Luminosity from absolute magnitude**

![formula](https://latex.codecogs.com/gif.latex?L%3D%5Csqrt%5B5%5D%7B100%7D%5E%7BM_%7BSun%7D-M%7D)

M = Absolute magnitude, L = Luminosity (Suns)

**Absolute magnitude from luminosity**

![formula](https://latex.codecogs.com/gif.latex?M%3DM_%7BSun%7D-2.5%5Ccdot%20%5Clog_%7B10%7D%28L%29)

M = Absolute magnitude, L = Luminosity (Suns)

**Visible magnitude from absolute magnitude and distance**

![formula](https://latex.codecogs.com/gif.latex?m%3DM-5&plus;5%5Ccdot%20%5Clog_%7B10%7D%28d%29)

m = Visible magnitude, M = Absolute magnitude, d = Distance (pc)

**Luminosity difference from absolute magnitudes**

![formula](https://latex.codecogs.com/gif.latex?%5CDelta%20L%3D%5Csqrt%5B5%5D%7B100%7D%5E%7B%28M_%7Bbig%7D-M_%7Bsmall%7D%29%7D)

L = Luminosity, M = Absolute magnitude

**Luminosity from mass**

![formula](https://latex.codecogs.com/gif.latex?L%3Dm%5E%7B3.5%7D)

L = Luminosity (Suns), m = Mass (Suns)

**Radius from mass (stars less massive than the Sun)**

![formula](https://latex.codecogs.com/gif.latex?r%3Dm%5E%7B0.8%7D)

r = Radius (Suns), m = Mass (Suns)

**Radius from mass (stars as massive or more massive than the Sun)**

![formula](https://latex.codecogs.com/gif.latex?r%3Dm%5E%7B0.57%7D)

r = Radius (Suns), m = Mass (Suns)

**Inner rim of habitable zone**

![formula](https://latex.codecogs.com/gif.latex?r_%7Bh%20_%7Binner%7D%7D%3D%5Csqrt%7B%5Cfrac%7BL%7D%7B1.1%7D%7D)

r(h(inner)) = Inner rim (AU), L = Luminosity (Suns). This is a conservative formula resulting in a narrow HZ.

**Outer rim of habitable zone**

![formula](https://latex.codecogs.com/gif.latex?r%20_%7Bh%20_%7Bouter%7D%7D%3D%5Csqrt%7B%5Cfrac%7BL%7D%7B0.53%7D%7D)

r(h(outer)) = Outer rim (AU), L = Luminosity (Suns). This is a conservative formula resulting in a narrow HZ.

**Main sequence life span from mass**

![formula](https://latex.codecogs.com/gif.latex?l%3D10%5E%7B10%7D%5Ccdot%20%28%5Cfrac%7B1%7D%7Bm%7D%29%5E%7B2.5%7D)

l = Life span (years), m = Mass (Suns)

**Luminosity relative to ZAMS (zero age main sequence)**

![formula](https://latex.codecogs.com/gif.latex?L%3D1&plus;10%5E%7B-10%7D%5Ccdot%20m%5E%7B2.5%7D%5Ccdot%20t)

L = Luminosity (Suns), m = Mass (Suns), t = Age of star (years)

**Orbital period of binary orbit from distance and mass**

![formula](https://latex.codecogs.com/gif.latex?T%3D2%5Cpi%20%5Ccdot%20%5Csqrt%7B%5Cfrac%7Bd%5E%7B3%7D%7D%7BG%5Ccdot%20%28m_%7B1%7D%20&plus;%20m_%7B2%7D%29%7D%7D)

T = Orbital period (s), d = Separation of bodies’ centers/sum of semi-major axes (m), G = Gravitational constant, m(1) and m(2) = Masses of orbiting bodies (kg)

**Barycenter of binary orbit**

![formula](https://latex.codecogs.com/gif.latex?d_%7Bb%7D%3D%5Cfrac%7Bd%7D%7B1&plus;%5Cfrac%7Bm_%7B1%7D%7D%7Bm_%7B2%7D%7D%7D)

d(b) = Distance of barycenter to center of first body (m), d = Distance between bodies’ centers (m), m(1) and m(2) = Masses of orbiting bodies (kg)


### Planet formulas ###

**Radius from mass and density**

![formula](https://latex.codecogs.com/gif.latex?r%3D%5Csqrt%5B3%5D%7B%5Cfrac%7B3m%7D%7B4%5Cpi%20%5Ccdot%20%5Crho%7D%7D)

r = Radius (m), m = Mass (kg), ρ = Density (kg/m³)

**Gravitational acceleration from mass and radius**

![formula](https://latex.codecogs.com/gif.latex?g%3D%5Cfrac%7BG%5Ccdot%20m%7D%7Br%5E2%7D)

g = Gravitational acceleration (m/s²), G = Gravitational constant, m = Body mass (kg), r = Body radius (m)

**Escape velocity from mass and radius**

![formula](https://latex.codecogs.com/gif.latex?v_%7Be%7D%3D%5Csqrt%7B%5Cfrac%7B2m%5Ccdot%20G%7D%7Br%7D%7D)

v(e) = Escape velocity (m/s), G = Gravitational constant, m = Mass (kg), r = Radius (m)

**Roche limit (rigid bodies) from densities**

![formula](https://latex.codecogs.com/gif.latex?d%3Dr_%7Bp%7D%5Ccdot%201.26%5Ccdot%20%5Csqrt%5B3%5D%7B%5Cfrac%7B%5Crho%20_%7Bp%7D%7D%7B%5Crho%20_%7Bs%7D%7D%7D)

d = Roche limit (m), r(p) = Planet radius (m), ρ(p) = Density of planet (kg/m³), ρ(s) = Density of satellite (kg/m³)

**Roche limit (fluid/loose bodies) from densities**

![formula](https://latex.codecogs.com/gif.latex?d%3Dr_%7Bp%7D%5Ccdot%202.44%5Ccdot%20%5Csqrt%5B3%5D%7B%5Cfrac%7B%5Crho%20_%7Bp%7D%7D%7B%5Crho%20_%7Bs%7D%7D%7D)

d = Roche limit (m), r(p) = Planet radius (m), ρ(p) = Density of planet (kg/m³), ρ(s) = Density of satellite (kg/m³)

**Orbital period from distance and mass**

![formula](https://latex.codecogs.com/gif.latex?T%3D%5Csqrt%7B%5Cfrac%7B4%5Cpi%20%5E2%5Ccdot%20d%5E3%7D%7BG%5Ccdot%20m%7D%7D)

T = Orbital period (s), d = Semi-major axis (m), G = Gravitational constant, m = Mass of orbited body (kg)

**Hill sphere**

![formula](https://latex.codecogs.com/gif.latex?r_%7Bh%7D%3Dd%5Ccdot%20%5Csqrt%5B3%5D%7B%5Cfrac%7Bm%7D%7B3m_%7Bo%7D%7D%7D)

r(h) = Radius of Hill sphere, d = Distance to orbited body, m = Mass of body, m(o) = Mass of orbited body

**Tidal force**

![formula](https://latex.codecogs.com/gif.latex?F%20_%7Bt%7D%3DG%5Ccdot%20m%5Ccdot%20%5Cfrac%7B2r%7D%7Bd%5E3%7D)

F(t) = Tidal force (per unit mass), G = Gravitational constant, m = Mass of causing body (kg), r = Radius of affected body (m), d = Distance between bodies (m)

**Habitable zone limits**

![formula](https://latex.codecogs.com/gif.latex?d%3D%5Csqrt%7B%5Cfrac%7BL%5Cdiv%20L_%7BSun%7D%7D%7BS_%7Be%7D%7D%7D)

d = Distance of HZ limit to the star (AU), L = Luminosity (Suns), S(e) = Normalized stellar flux (runaway greenhouse = 1.41; moist greenhouse = 1.107; 1st condensation = 0.53; maximum greenhouse = 0.356)

**Solar irradiance**

![formula](https://latex.codecogs.com/gif.latex?R%3DL%5Ccdot%20G_%7BSC%7D%5Ccdot%20%28%5Cfrac%7B1%7D%7Bd%7D%29%5E%7B2%7D)

R = Irradiance (W/m²), L = Luminosity of star (Suns), G(SC) = Solar constant (1,361 W/m²), d = Distance of planet to star (AU)

**Effective temperature**

![formula](https://latex.codecogs.com/gif.latex?T%20_%7Be%7D%3D%5Csqrt%5B4%5D%7B%5Cfrac%7B%281-A%29%5Ccdot%20L%7D%7B16%5Cpi%20%5Ccdot%20d%5E2%5Ccdot%20%5Csigma%20%7D%7D)

T(e) = Effective temperature (K), A = Bond albedo of planet, L = Luminosity of star (W), d = Distance to star (m), σ = Stefan-Boltzmann constant

**Surface temperature**

![formula](https://latex.codecogs.com/gif.latex?T%20_%7Bs%7D%3DT%20_%7Be%7D%5Ccdot%20%5Csqrt%5B4%5D%7B%5Cfrac%7B1%7D%7B1-%5Cfrac%7B%5Cepsilon%20%7D%7B2%7D%7D%7D)

T(s) = Surface temperature (K), T(e) = Effective temperature (K), ε = Atmospheric absorption (0-1)

**Land area**

![formula](https://latex.codecogs.com/gif.latex?A%20_%7Bl%7D%3D4%5Cpi%20%5Ccdot%20r%5E2%5Ccdot%20A%20_%7Blp%7D)

A(l) = Land area (km²), r = Planet radius (km), A(l(p)) = Land percentage (0-1)


### Satellite formulas ###

**Visual diameter**

![formula](https://latex.codecogs.com/gif.latex?d%20_%7Bv%7D%3D2%5Ccdot%20%5Carcsin%28%5Cfrac%7Br%7D%7Bd%7D%29)

d(v) = Visual diameter (rad), r = Radius of satellite (km), d = Distance to satellite (km)

**Visual area from visual diameter**

![formula](https://latex.codecogs.com/gif.latex?A%20_%7Bv%7D%3D%5Cpi%20%5Ccdot%20%28%5Cfrac%7Bd%20_%7Bv%7D%7D%7B2%7D%29%5E2)

A(v) = Visual area (rad²), d(v) = Visual diameter (rad)

**Illuminance**

![formula](https://latex.codecogs.com/gif.latex?E%20_%7Bv%7D%3D%5Cfrac%7BA%20_%7Bv%7D%5Ccdot%20%28%5Cfrac%7BA%20_%7Bb%7D%7D%7B0.12%7D%29%7D%7B%28%5Cfrac%7B%5Cpi%20%7D%7B48900%7D%29%7D)

E(v) = Illuminance (full moons; ≈ 0.25 lux), A(v) = Visual area (rad²), A(b) = Bond albedo (0-1)

48900 is a shorthand for 1 divided by half the Moon’s angular diameter (in radians) squared. 0.12 is the Moon’s bond albedo.


### Compact object formulas ###

**Schwarzschild radius**

![formula](https://latex.codecogs.com/gif.latex?r%20_%7Bs%7D%3D%5Cfrac%7B2G%5Ccdot%20m%7D%7Bc%5E2%7D)

r(s) = Schwarzschild radius (m), G = Gravitational constant, m = Mass (kg), c = Speed of light (m/s)

**Black hole lifetime**

![formula](https://latex.codecogs.com/gif.latex?t%20_%7Bl%7D%3Dm%5E3%5Ccdot%20%5Cfrac%7B5120%5Ccdot%20%5Cpi%20%5Ccdot%20G%5E2%7D%7B%5Chbar%5Ccdot%20c%5E4%7D)

t(l) = Lifetime (s), m = Mass (kg), G = Gravitational constant, ℏ = Dirac constant, c = Speed of light (m/s)


### Disaster formulas ###

**Impactor mass**

![formula](https://latex.codecogs.com/gif.latex?m%3D%5Cfrac%7B4%7D%7B3%7D%5Ccdot%20%5Cpi%20%5Ccdot%20%5Crho%20%5Ccdot%20r%5E3)

m = Impactor mass (kg), ρ = Impactor density (kg/m³), r = Impactor radius (m)

**Impactor kinetic energy**

![formula](https://latex.codecogs.com/gif.latex?K%3D%5Cfrac%7B1%7D%7B2%7D%5Ccdot%20m%5Ccdot%20v%5E2)

K = Impactor kinetic energy (J), m = Impactor mass (kg), v = Impactor velocity (m/s)

**Impact crater approximate size**

![formula](https://latex.codecogs.com/gif.latex?d_%7Bc%7D%3D%28%5Cfrac%7BK%7D%7B%284.184%5Ccdot%2010%5E%7B12%7D%29%7D%29%5E%7B0.3%7D%5Ccdot%2046)

d(c) = Approximate crater diameter (m), K = Impactor kinetic energy (J)

4.184 × 10^12 is the explosion energy of 1 kt TNT in joules. 46 is the diameter of the crater left by the explosion of 1 kt TNT (in meters).

**Impact crater size lower bound**

![formula](https://latex.codecogs.com/gif.latex?d_%7Bcrlower%7D%3D%5Cfrac%7Bd_%7Bc%7D%7D%7B3.48%7D)

d(crlower) = Crater diameter lower bound, d(c) = approximate crater diameter

**Impact crater size upper bound**

![formula](https://latex.codecogs.com/gif.latex?d_%7Bcrupper%7D%3Dd_%7Bc%7D%5Ccdot%203.48)

d(crupper) = Crater diameter upper bound, d(c) = approximate crater diameter

**Bomb blast maximum fireball radius**

![formula](https://latex.codecogs.com/gif.latex?r_%7Bmax%7D%3DE%5E%7B0.4%7D%5Ccdot%2039)

r(max) = Maximum fireball radius (m), E = Bomb yield (kt TNT)

This is an intermediate formula between the approximate fireball radii of aerial and ground-based detonations. Use a multiplicator of 33.5 for aerial and 44 for ground-based detonations.

**Bomb blast fireball duration**

![formula](https://latex.codecogs.com/gif.latex?t%3DE%5E%7B0.45%7D%5Ccdot%200.2)

t = Fireball duration (s), E = Bomb yield (kt TNT)

**Bomb blast crater diameter**

![formula](https://latex.codecogs.com/gif.latex?d%3DE%5E%7B0.3%7D%5Ccdot%2046)

d = Crater diameter (m), E = Bomb yield (kt TNT)

**Bomb blast shockwave radius**

![formula](https://latex.codecogs.com/gif.latex?r%3DE%5E%7B%5Cfrac%7B1%7D%7B5%7D%7D%5Ccdot%20%5CDelta%20t%5E%7B%5Cfrac%7B2%7D%7B5%7D%7D%5Ccdot%20%5Crho%20%5E%7B-%5Cfrac%7B1%7D%7B5%7D%7D)

r = Shockwave radius (m), E = Explosion energy (J), Δt = Time since detonation (s), ρ = Mass density of medium (kg/m³)


### Travel formulas ###

**Time dilation (observer time)**

![formula](https://latex.codecogs.com/gif.latex?%5CDelta%20_%7Bt%7D%3D%5Cfrac%7B1%7D%7B%5Csqrt%7B1-%5Cfrac%7Bv%5E2%7D%7Bc%5E2%7D%7D%7D)

t = Time, v = Velocity (m/s), c = Speed of light (m/s)

**Uniform acceleration time**

![formula](https://latex.codecogs.com/gif.latex?t%20_%7Ba%7D%3D%5Cfrac%7Bv%20_%7Bf%7D-v%20_%7Bi%7D%7D%7Ba%7D)

t(a) = Acceleration time (s), v(f) = Final velocity (m/s), v(i) = Initial velocity (m/s), a = Acceleration (m/s²)

**Uniform acceleration distance**

![formula](https://latex.codecogs.com/gif.latex?d%3D%5Cfrac%7B%28v%20_%7Bi%7D&plus;v%20_%7Bf%7D%29%5Ccdot%20t%20_%7Ba%7D%7D%7B2%7D)

d = Distance (m), v(i) = Initial velocity (m/s), v(f) = Final velocity (m/s), t(a) = Acceleration time (s)
