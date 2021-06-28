## SFCalcSheet formula collection ##

This is an index of most formulas used internally by [SFCalcSheet](https://github.com/lortordermur/sfcalcsheet). If you find a mistake here, don’t hesitate and [file an issue](https://github.com/lortordermur/sfcalcsheet/issues).


### Star formulas ###

**Luminosity from absolute magnitude**

[[images/formulas/formula-luminosity-from-absolute-magnitude.png]]

L = Luminosity (Suns), M = Absolute magnitude

**Absolute magnitude from luminosity**

[[images/formulas/formula-absolute-magnitude-from-luminosity.png]]

M = Absolute magnitude, L = Luminosity (Suns)

**Visible magnitude from absolute magnitude and distance**

[[images/formulas/formula-visible-magnitude-from-absolute-magnitude-and-distance.png]]

m = Visible magnitude, M = Absolute magnitude, d = Distance (pc)

**Luminosity difference from absolute magnitudes**

[[images/formulas/formula-luminosity-difference-from-absolute-magnitudes.png]]

L = Luminosity, M = Absolute magnitude

**Luminosity from mass**

[[images/formulas/formula-luminosity-from-mass.png]]

L = Luminosity (Suns), m = Mass (Suns)

**Radius from mass (stars less massive than the Sun)**

[[images/formulas/formula-radius-from-mass-stars-less-massive-than-the-sun.png]]

r = Radius (Suns), m = Mass (Suns)

**Radius from mass (stars as massive or more massive than the Sun)**

[[images/formulas/formula-radius-from-mass-stars-as-massive-or-more-massive-than-the-sun.png]]

r = Radius (Suns), m = Mass (Suns)

**Inner rim of habitable zone**

[[images/formulas/formula-inner-rim-of-habitable-zone.png]]

r(h(inner)) = Inner rim (AU), L = Luminosity (Suns). This is a conservative formula resulting in a narrow HZ. Use the “habitable zone limits” formula for more flexibility.

**Outer rim of habitable zone**

[[images/formulas/formula-outer-rim-of-habitable-zone.png]]

r(h(outer)) = Outer rim (AU), L = Luminosity (Suns). This is a conservative formula resulting in a narrow HZ. Use the “habitable zone limits” formula for more flexibility.

**Main sequence life span from mass**

[[images/formulas/formula-main-sequence-life-span-from-mass.png]]

l = Life span (years), m = Mass (Suns)

**Luminosity relative to ZAMS (zero age main sequence)**

[[images/formulas/formula-luminosity-relative-to-zams-zero-age-main-sequence.png]]

L = Relative luminosity (ZAMS = 1), m = Mass (Suns), t = Age of star (years)

**Orbital period of binary orbit from distance and mass**

[[images/formulas/formula-orbital-period-of-binary-orbit-from-distance-and-mass.png]]

T = Orbital period (s), d = Separation of bodies’ centers/sum of semi-major axes (m), G = Gravitational constant, m(1) and m(2) = Masses of orbiting bodies (kg)

**Barycenter of binary orbit**

[[images/formulas/formula-barycenter-of-binary-orbit.png]]

d(b) = Distance of barycenter to center of first body (m), d = Distance between bodies’ centers (m), m(1) and m(2) = Masses of orbiting bodies (kg)


### Planet formulas ###

**Radius from mass and density**

[[images/formulas/formula-radius-from-mass-and-density.png]]

r = Radius (m), m = Mass (kg), ρ = Density (kg/m³)

**Gravitational acceleration from mass and radius**

[[images/formulas/formula-gravitational-acceleration-from-mass-and-radius.png]]

g = Gravitational acceleration (m/s²), G = Gravitational constant, m = Body mass (kg), r = Body radius (m)

**Escape velocity from mass and radius**

[[images/formulas/formula-escape-velocity-from-mass-and-radius.png]]

v(e) = Escape velocity (m/s), G = Gravitational constant, m = Mass (kg), r = Radius (m)

**Roche limit (rigid bodies) from densities**

[[images/formulas/formula-roche-limit-rigid-bodies-from-densities.png]]

d = Roche limit (m), r(p) = Planet radius (m), ρ(p) = Density of planet (kg/m³), ρ(s) = Density of satellite (kg/m³)

**Roche limit (fluid/loose bodies) from densities**

[[images/formulas/formula-roche-limit-fluid-loose-bodies-from-densities.png]]

d = Roche limit (m), r(p) = Planet radius (m), ρ(p) = Density of planet (kg/m³), ρ(s) = Density of satellite (kg/m³)

**Orbital period from distance and mass**

[[images/formulas/formula-orbital-period-from-distance-and-mass.png]]

T = Orbital period (s), d = Semi-major axis (m), G = Gravitational constant, m = Mass of orbited body (kg)

**Hill sphere**

[[images/formulas/formula-hill-sphere.png]]

r(h) = Radius of Hill sphere (m), d = Distance to orbited body (m), m = Mass of body (kg), m(o) = Mass of orbited body (kg)

**Tidal force**

[[images/formulas/formula-tidal-force.png]]

F(t) = Tidal force (m/s²), G = Gravitational constant, m = Mass of causing body (kg), r = Radius of affected body (m), d = Distance between bodies (m)

**Habitable zone limits**

[[images/formulas/formula-habitable-zone-limits.png]]

d = Distance of HZ limit to the star (AU), L = Luminosity (Suns), S(e) = Normalized stellar flux (runaway greenhouse = 1.41; moist greenhouse = 1.107; 1st condensation = 0.53; maximum greenhouse = 0.356)

**Solar irradiance**

[[images/formulas/formula-solar-irradiance.png]]

R = Irradiance (W/m²), L = Luminosity of star (Suns), G(SC) = Solar constant (1,361 W/m²), d = Distance of planet to star (AU)

**Effective temperature**

[[images/formulas/formula-effective-temperature.png]]

T(e) = Effective temperature (K), A = Bond albedo of planet, L = Luminosity of star (W), d = Distance to star (m), σ = Stefan-Boltzmann constant

**Surface temperature**

[[images/formulas/formula-surface-temperature.png]]

T(s) = Surface temperature (K), T(e) = Effective temperature (K), ε = Atmospheric absorption (0-1)

**Land area**

[[images/formulas/formula-land-area.png]]

A(l) = Land area (km²), r = Planet radius (km), A(l(p)) = Land percentage (0-1)


### Satellite formulas ###

**Visual diameter**

[[images/formulas/formula-visual-diameter.png]]

d(v) = Visual diameter (rad), r = Radius of satellite (km), d = Distance to satellite (km)

**Visual area from visual diameter**

[[images/formulas/formula-visual-area-from-visual-diameter.png]]

A(v) = Visual area (rad²), d(v) = Visual diameter (rad)

**Illuminance**

[[images/formulas/formula-illuminance.png]]

E(v) = Illuminance (full moons; ≈ 0.25 lux), A(v) = Visual area (rad²), A(b) = Bond albedo (0-1)

48900 is a shorthand for 1 divided by half the Moon’s angular diameter (in radians) squared. 0.12 is the Moon’s bond albedo.


### Compact object formulas ###

**Schwarzschild radius**

[[images/formulas/formula-schwarzschild-radius.png]]

r(s) = Schwarzschild radius (m), G = Gravitational constant, m = Mass (kg), c = Speed of light (m/s)

**Black hole lifetime**

[[images/formulas/formula-black-hole-lifetime.png]]

t(l) = Lifetime (s), m = Mass (kg), G = Gravitational constant, ℏ = Dirac constant, c = Speed of light (m/s)


### Disaster formulas ###

**Impactor mass**

[[images/formulas/formula-impactor-mass.png]]

m = Impactor mass (kg), ρ = Impactor density (kg/m³), r = Impactor radius (m)

**Impactor kinetic energy**

[[images/formulas/formula-impactor-kinetic-energy.png]]

K = Impactor kinetic energy (J), m = Impactor mass (kg), v = Impactor velocity (m/s)

**Impact crater approximate size**

[[images/formulas/formula-impact-crater-approximate-size.png]]

d(c) = Approximate crater diameter (m), K = Impactor kinetic energy (J)

4.184 × 10^12 is the explosion energy of 1 kt TNT in joules. 46 is the diameter of the crater left by the explosion of 1 kt TNT (in meters).

**Impact crater size lower bound**

[[images/formulas/formula-impact-crater-size-lower-bound.png]]

d(crlower) = Crater diameter lower bound, d(c) = approximate crater diameter

**Impact crater size upper bound**

[[images/formulas/formula-impact-crater-size-upper-bound.png]]

d(crupper) = Crater diameter upper bound, d(c) = approximate crater diameter

**Energy of matter/antimatter annihilation**

[[images/formulas/formula-energy-of-antimatter-annihilation.png]]

E = Released energy (J), m = Total reaction mass (kg), c = Speed of light (m/s)

**Bomb blast maximum fireball radius**

[[images/formulas/formula-bomb-blast-maximum-fireball-radius.png]]

r(max) = Maximum fireball radius (m), E = Bomb yield (kt TNT)

This is an intermediate formula between the approximate fireball radii of aerial and ground-based detonations. Use a multiplicator of 33.5 for aerial and 44 for ground-based detonations.

**Bomb blast fireball duration**

[[images/formulas/formula-bomb-blast-fireball-duration.png]]

t = Fireball duration (s), E = Bomb yield (kt TNT)

**Bomb blast crater diameter**

[[images/formulas/formula-bomb-blast-crater-diameter.png]]

d = Crater diameter (m), E = Bomb yield (kt TNT)

**Bomb blast shockwave radius**

[[images/formulas/formula-bomb-blast-shockwave-radius.png]]

r = Shockwave radius (m), E = Explosion energy (J), Δt = Time since detonation (s), ρ = Mass density of medium (kg/m³)

**Earthquake energy**

[[images/formulas/formula-earthquake-magnitude-to-joules.png]]

E = Released energy (J), M = Earthquake magnitude


### Travel formulas ###

**Time dilation (outside observer) / relativistic mass**

[[images/formulas/formula-time-dilation-observer-time.png]]

t = Time, v = Velocity (m/s), c = Speed of light (m/s)

**Uniform acceleration time**

[[images/formulas/formula-uniform-acceleration-time.png]]

t(a) = Acceleration time (s), v(f) = Final velocity (m/s), v(i) = Initial velocity (m/s), a = Acceleration (m/s²)

**Uniform acceleration distance**

[[images/formulas/formula-uniform-acceleration-distance.png]]

d = Distance (m), v(i) = Initial velocity (m/s), v(f) = Final velocity (m/s), t(a) = Acceleration time (s)
