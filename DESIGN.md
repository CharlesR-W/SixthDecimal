# SIXTH DECIMAL — design

A Zachtronics-style measurement game about torsion balances and related
apparatus. The player builds apparatus, runs it in a simulated room, analyses
strip charts, and publishes `value ± u`. The game is scored on how well the
published intervals match constants that nobody, including the developer, has
seen. Static web app, no build step, no server.

Revised 2026-12-05 after the Codex review (`docs/codex-critique.md`). §15 lists
what changed and why.

## 1. Pitch

It is 1924. You run the precision bench of a small standards laboratory. Clients
send contracts ("weigh the Earth", "is bismuth diamagnetic?", "bound any failure
of the inverse-square law"). You buy and assemble parts, write a run schedule,
watch the spot of light walk across the scale, reduce the record, and publish.
The Committee on Constants later compares your paper with the truth. If it
disagrees by more than three of your standard uncertainties, you receive a
retraction notice and a fine.

Four ideas carry the game:

1. **The universe is sealed.** Each career draws its own G, N_A (and so k_B
   and e), c, an inverse-square exponent deviation δ, a composition coupling ε,
   and material susceptibilities from a sealed seed. They are drawn from wide
   priors that do not centre on our world's values, so memorised values are no
   help. Nobody sees the values until the career is locked. The game rewards a
   good measurement, not recall.
2. **Uncertainty is the deliverable.** Each contract has one preassigned
   scored form, and every form is a proper scoring rule (§8). A tight interval
   that contains the truth scores well. An overconfident one scores badly and
   draws a retraction notice. An inflated one scores poorly. Each paper is
   scored against the report that the printed prior alone would give, on the
   same truth, so that report is worth exactly zero decimals in every universe,
   and an honest report is worth at least zero in expectation whatever the
   player's data showed. The player's own error budget, which includes the
   systematics they argue for, is the craft being tested.
3. **Every fluctuation has a cause.** Nothing is scaled by a noise parameter.
   The trace is the output of a bench in a room that has a radiator, a door,
   an ocean 200 km away, a tram line, an observer with a body temperature of
   37 °C, and a fibre that remembers how it was twisted. Each disturbance comes
   from a modelled mechanism, has a signature that the purchasable
   instruments can see, and has at least one physical countermeasure (§5).
4. **Each contract has a different main enemy.** The campaign is a tour of the
   classic disturbances in precision measurement: convection, creep, Brownian
   motion, radiometric gas forces, magnetic contamination and gravity
   gradients. Several contracts measure the same constant by different methods,
   so the player's own results can disagree with one another. That disagreement
   is the main diagnostic the game offers, as it is in real metrology.

The two audiences are equal. A trained physicist and a friend who knows algebra
should both enjoy it. The friend is supported by calculators, a worksheet that
propagates uncertainty, and a strip chart with tools. The physicist gains
decimals by modelling. Nothing is written as edutainment, and there are no
tutorials. Memos are opt-in (§9.3).

Name: the claim that the future of physics lies "in the sixth place of decimals"
(Michelson, 1894). It is a goal no player reaches.

## 2. The universe and the seal

### 2.1 Hidden constants (career universe)

Each constant is drawn once per career. The contract card prints the prior
support, which is the same for every career.

| symbol | prior | used by |
|---|---|---|
| G | log-uniform [4.0, 11.0] × 10⁻¹¹ m³ kg⁻¹ s⁻² | every gravitational torque, gradient, end effect |
| N_A | log-uniform [3.5, 10] × 10²³ mol⁻¹ | k_B = R/N_A, e = F/N_A (R, F are honest Handbook values, §2.3) |
| c | log-uniform [2.0, 4.5] × 10⁸ m s⁻¹ | radiation pressure; ε₀ = 1/(μ₀c²) in electrostatics |
| δ | 0 with p = 0.6; else ±log-uniform [10⁻⁵, 3×10⁻³] | pair force F = G m M r⁻² (r/r₀)^−δ, r₀ = 0.2 m; G is the force constant at r₀ (§4.5) |
| ε | 0 with p = 0.7; else ±, scaled so that η(Al–Pt) is log-uniform in [10⁻¹¹, 3×10⁻⁸] | extra acceleration ε·q_i·a_⊥,src on body i; q is the dimensionless baryon number per atomic mass unit (Handbook); a_⊥ is a source's gravitational acceleration perpendicular to the local plumb line (§4.5) |
| χ_X | per sample class: sign − with p = 0.7, \|χ\| log-uniform [2×10⁻⁵, 5×10⁻⁴] | Faraday-balance force |

**Units.** The laboratory uses a fictional 1924 system that behaves like the
pre-1960 SI. The metre is the International Prototype Metre, a material
standard that does not depend on c, so c is a measured quantity. (In our world
c became exact only in 1983.) The second is a fixed fraction of the mean solar
day, realised by the laboratory's pendulum clock and the daily time signal. The
kilogram is a prototype, and the kelvin is fixed by the triple point of water.
μ₀ = 4π × 10⁻⁷ exactly by convention, so ε₀ = 1/(μ₀c²) is measured through c.
Electrical quantities are realised from a standard cell and a standard
resistor, each with a stated uncertainty. That makes e and k_B measured
quantities. Matter is specified macroscopically: density, elastic moduli,
viscosity and conductivities are Handbook or datasheet values and do not depend
on N_A. A single `universe` object feeds every model, so the constants are
consistent everywhere.

A physicist who measures k_B well can predict e = k_B·F/R. This is intended:
it is the kind of consistency argument that Birge made about the constants. A
consistency argument is not an independent method, though, so contracts that
ask for an independent method also score an apparatus observable that only
that apparatus can supply (§8.1).

### 2.2 Instance (also sealed, per career)

The rooms (§3.1) are drawn per career: gradients, HVAC period, field map,
microseism level, tram timetable, the bench's position relative to the
radiator. Every purchased part is an individual drawn within its datasheet spec
and keyed by purchase serial: fibre diameter, loss angle, creep amplitude,
temperature coefficient, mirror offset, magnetic impurity moment, the
centre-of-mass offset of a source mass, the density non-uniformity of a shell.
Each instrument has a hidden calibration bias within its stated accuracy. The
instance also fixes sample contamination, the client devices for FLOOR and
the rival apparatus for RETRACTION, including which mechanism was injected.

**Fairness rule.** Every systematic does one of two things. It stays inside a
spec printed on a datasheet, or it comes from a mechanism whose signature is
observable with the instruments in that contract's shop *and* that an
affordable intervention in that shop can distinguish from the other plausible
culprits. The suite checks the first half by ablation and the second half by
discrimination tests (§11.3). Only playtests check whether players actually
discover it. The Handbook is honest: every tabulated value is truth +
N(0, u_stated).

### 2.3 Handbook values (honest, uncertain)

Local g, Earth radius R_E, latitude, gas constant R, Faraday constant F, air
viscosity η_air(T) and mean free path λ_air(P, T), the molar mass of air,
densities, shear moduli and their temperature coefficients, baryon number per
atomic mass unit q for each material, thermal properties (tabulated with
temperature), and oil density and vapour pressure. Each has a stated u, and the
true value is drawn within it.

### 2.4 Seeds, streams, commitment

```
saveSeed      256 bits, crypto.getRandomValues at career start
universeKey   = H(saveSeed, "universe")       → §2.1
instanceKey   = H(saveSeed, "instance")       → §2.2 (parts keyed by serial)
labKey        = H(saveSeed, "lab")            → all physical noise (below)
commitment    = SHA-256(saveSeed ‖ engineVersion ‖ contractSetHash), on the title page
```

- **One lab, one clock.** The laboratory has one absolute clock and one
  continuous state (§4.11). A recording is a window on the lab, not a restart:
  starting a recording does not restart the weather, choose a new oscillator
  energy or clear creep.
- **Counter-based noise.** Each physical noise source j (the gas bath, the
  fibre bath, each exogenous process, each instrument's read noise) draws its
  normals from a counter-based generator (Philox-4×32-10) keyed by
  `(labKey, j, n, a, c)`. n is the step index on the bench's fixed lab grid
  (§4.11). a is the dyadic address of a sub-grid node inside step n (empty for
  the grid step itself, §4.11). c is the component index within source j's
  draw: a covariance factor of rank r_j uses c = 0 … r_j − 1, and each Philox
  block supplies the normals for c = 2b and 2b + 1. A read-noise draw is keyed
  by the instrument, its exposure's start on the dyadic clock, and c. Every
  normal therefore has its own key, so there is no carried Box–Muller spare and
  no stream position to drift. Because keys are absolute, a trace does not
  depend on chunking, playback speed, stopping and resuming, unrecorded waits,
  adding a sensor, or switching an unrelated mechanism on or off.
- **Paired comparisons.** Each bath is sampled with its own covariance factor
  (§4.11), so a paired ablation or a hardware change keeps common random
  numbers for every bath. The physical response still changes when a coupling
  changes; what is shared is the bath's normals, not the trace. Traces are
  compared exactly only where §11.1 says so, and in distribution elsewhere.
- **Saves** are a versioned event log with checkpoints of the full lab state,
  plus every recorded sample (§4.11). Replaying a stored run reads its stored
  samples, so it reproduces its readings on any engine. A save pins
  `engineVersion`, `modelVersion` and `rngVersion`; an engine with a different
  version shows the stored records but refuses to resimulate them.
- At career lock (§8.4) the game reveals `saveSeed`. The player can check it
  against the commitment shown since day 1, which shows that the truth was not
  changed after publication. Because the commitment includes the engine
  version and the contract definitions, the check also verifies that the
  inputs were fixed.

### 2.5 What the seal is and is not

The game is a client-side JS app, so the seal is a matter of discipline and
not of cryptography. Someone who opens devtools can find the seed. The goal is
that nobody sees the truth by accident, and that holds for the developer too:

- `src/sealed/` exports exactly `createWorld(saveSeed)` for the simulation
  worker, `judge(saveSeed, publication)` returning `{standing, claimed}`
  (§8.3), and `reveal(saveSeed, lockRecord)`, which refuses unless the career
  is locked. No other module imports from `sealed/`. A test enforces this on
  the import graph.
- In the save, the seed is XOR-masked so that the export JSON does not show it
  in plain text.
- **Standing queries.** A standing leaks at most one bit per paper, and one
  per erratum, along one forward-only history. The bit is an aggregate over
  every scored part of the paper (both parts of a null, both pairs or samples,
  constant and apparatus observable): a notice never says which part failed,
  and the fine is the same whichever did (§8.3). Restoring an older export
  starts a branch on which the player could query standings again. The career
  ledger is a hash chain of every import and every `judge()` call, and the
  reveal prints the number of branches and queries. This discloses re-querying;
  it cannot prevent it.
- **Developer-blind rule** (from AstronomyGame). The user may play their own
  career blind while agents build the game. Agents and tests never decode a
  real save, never print `universe` or `instance` values for one, and never put
  them in chat, commits or docs. Tests use **open universes** (`open:<n>`
  seeds, listed in `test/fixtures/open-seeds.json`), whose values may be
  printed. Sealed-path tests assert only distributional properties over open
  seeds, plus booleans.
- **Teaching bench.** Any contract can be played in an open universe that is
  separate from the career. Its truth and z are revealed on publication. This
  is opt-in practice and has no effect on the career.

## 3. The room and the bench

### 3.1 Rooms (exogenous, seeded per career)

| room | thermal | seismic / magnetic | cost |
|---|---|---|---|
| ground floor | daily ±1.5 K; radiator cycling 15–40 min ±0.3 K; gradient 0.2–1 K m⁻¹ that rises when the radiator is on; door events | trams on weekdays 06–23 h (ground tilt, field transients ~1 µT); footsteps | free |
| basement | daily ±0.2 K, weather OU ±0.5 K over days, gradient 0.05 K m⁻¹ | microseism as everywhere; trams attenuated ×10 | rent per day |
| vault | ±0.02 K; cryo/liquid-air supply | quiet; steel-free | rent ×4; later contracts |

All rooms share the oceanic microseism (narrowband around 0.15 Hz, with an
amplitude that changes with the seeded "season"). They also share a static
Earth field and a seeded static field map from building steel. The far room
air is prescribed by these processes; the air next to the bench is a
responsive node (§4.3).

### 3.2 Parts (shop and inventory)

Parts the player buys stay in a lab inventory between contracts. This plays the
role of MachineEpsilon's library. A characterised fibre keeps the logbook
values the player measured, but re-hanging it starts creep again (§4.2).

| class | options (datasheet spec; individual draw within spec) |
|---|---|
| fibre | Sold by preparation, diameter and length. Each datasheet gives measured *ranges*, not single values, for loss angle, creep, strength and tempco at a stated load and temperature, with surface and clamp losses included. Silk (φ ~ 10⁻², large creep). Hard-drawn copper (G_s = 45 GPa, φ 5×10⁻³–10⁻², rated 150 MPa). Tungsten as drawn (G_s = 160 GPa, φ 0.5–2×10⁻³, rated 1.5 GPa) or annealed (φ 1–3×10⁻⁴, rated 0.6 GPa), sold from 20 µm. Fused quartz drawn to order (G_s = 31 GPa, φ_bulk ~ 10⁻⁵ plus surface loss ∝ 1/d, 3–20 µm, fragile: breaks above its seeded σ_b, which lies within the rated range). Diameter tolerance ±5 % (hard; uniform within), so κ ∝ d⁴ is uncertain by about ±20 % until measured. The printed stiffness tempco is the effective one, α_κ = α_G + 3α_L, which includes the thermal expansion of d and ℓ. |
| beam, end masses, mirror | pine, brass, aluminium, glass; lead, gold, platinum, aluminium spheres; mirrors (offset from axis ≤ spec; mount inertia ≤ spec). Magnetic cleanliness grade. |
| source masses | lead spheres 158 kg / 7 kg / 1 kg, tungsten; carriage moved by hand, by remote pulley, or by motor; CoM offset ≤ spec; heater jacket per mass. Shells and cylinders for INVERSE SQUARE. |
| enclosures | glass draft bell; wooden case; brass case; thick copper inner case (high lateral conductance); foil radiation shield; water-jacket thermostat (on/off controller, cycles ±0.05 K); vacuum vessels by size; small sealed cell; liquid-air jacket |
| vacuum | rotary pump (to ~1 Pa, vibrates, warms the room), diffusion stage (to ~10⁻⁴ Pa, needs foreline < 10 Pa), valve, bake-out heater, McLeod gauge (slow, accurate), Pirani gauge (fast, gas-dependent bias) |
| isolation | stone pier, rubber mounts, spring stack (f_iso, Q_iso), eddy-current damper (adds a magnet) |
| magnetics | coils, Helmholtz pair, electromagnet to 1 T, μ-metal can (attenuation per layer; saturates; degausser), magnetometer, acid-etch cleaning |
| optics | lamps (power levels, warm-up, ageing), scales at chosen distance D, eye reading or telescope (read from outside the room), photo-recorder (automatic, finer), enclosed lever tube, fixed reference mirror on the case, bolometer with electrical-substitution heater |
| metrology | thermometers (mercury ±0.1 K, platinum resistance ±0.01 K), differential thermocouples, caliper, micrometer, cathetometer, balance, gauge blocks, standard metre, pendulum clock + daily time signal, voltmeter, standard cell, standard resistor |

### 3.3 Metrology

Measuring a length, mass, temperature or voltage is a schedule action that
costs lab time and returns `reading`. The reading equals truth × (1 + b_scale)
+ b_offset + N(0, σ_read). The biases b are hidden.

Datasheets state each term in one of three forms, and the Handbook says which.
A **hard tolerance** ±a means the hidden bias is uniform within ±a, so its
standard uncertainty is a/√3, and it persists across repeat readings. A
**standard uncertainty** u means a Gaussian bias. A **95 % interval** is
labelled as such. One standard determines one bias. A zero (ice point,
wrung gauge blocks, short circuit) fixes b_offset, and a second standard (steam
point, a second gauge block, the standard metre) fixes b_scale. A calibration
against one standard leaves the other term's stated uncertainty in place, and
the worksheet carries both terms with their covariance. A player who carries
the stated accuracies into the budget is calibrated without calibrating.
Calibrating earns decimals.

## 4. Physics model

Every model is a set of explicit equations with declared simplifications
(§4.12). The Manual's appendix "Laws of this laboratory" publishes the model
classes without parameter values. Physicists may read it, and nobody needs to.

### 4.1 Torsion core (stochastic ODE)

The state is x = (θ, θ̇, q₁ … q_K), where θ is the twist of the beam from the
lab frame and q_k are the fibre's anelastic coordinates (§4.2). ψ_g(t) is the
ground twist at the fibre clamp after the isolation filter (§4.6). θ₀(t) is
the fibre's zero (creep and thermal torsion, §4.2).

```
I θ̈ = −κ₀ (θ − ψ_g − θ₀) − Σ_k κ_k (θ − ψ_g − θ₀ − q_k) − γ_gas θ̇
      + τ_ext(t, θ) + √(2 k_B T_gas γ_gas) ξ₀(t)
η_k q̇_k = κ_k (θ − ψ_g − θ₀ − q_k) + √(2 k_B T_f η_k) ξ_k(t),   η_k = κ_k τ_k
```

ξ are independent unit white noises. Each dissipative element carries its own
fluctuation–dissipation noise at its own bath temperature: the gas at T_gas,
the fibre at T_f.

**Equilibrium, and when it applies.** Suppose T_gas = T_f = T, the clamp is
fixed, θ₀ and every parameter are constant, there is no drive, and the total
static stiffness κ₀ + κ_g is positive. Then the stationary distribution is
Gaussian with energy ½[(κ₀ + κ_g)θ² + Σ_k κ_k(θ − q_k)²] + ½Iθ̇². Integrating
out the q_k gives ⟨θ²⟩ = k_BT/(κ₀ + κ_g) and ⟨θ̇²⟩ = k_BT/I (§11.1). Unequal
bath temperatures, pump-down, cooling transients and seismic forcing are not
equilibrium. Their covariance is computed from the model and never assumed.
Reference runs in tests start from the joint stationary distribution of every
coordinate, including the slowest q_k (τ = 10⁷ s, about 116 days). A career
bench starts from its actual history (§4.11).

τ_ext is the sum of gravity (§4.5), convection and radiometric torques (§4.4),
magnetic (§4.7), radiation (§4.8), electrostatic patch, tilt × imbalance
(§4.6), and the client's devices. Gravity enters with its stiffness:
τ_g(θ) ≈ τ_g(θ*) − κ_g (θ − θ*), with κ_g = −∂τ_g/∂θ. It is re-linearised at
every schedule event and every 60 s of game time. κ_g is the period shift that
the time-of-swing method uses.

**Mechanical range.** The case has stops at |θ| = θ_stop, set by clearances
and never more than 0.03 rad. Reaching a stop is an inelastic contact: θ is
held at the stop, θ̇ reverses with restitution e_s, and the contact is logged
as a knock, which is a creep event (§4.2). A configuration with
κ₀ + κ_g ≤ 0 is unstable and drives the beam to a stop. The optical scale has a
finite range, and outside it the spot channel reads "off scale".

### 4.2 Fibre

```
κ_u = π G_s(T_f) d⁴ / (32 ℓ)                     unrelaxed (high-frequency) constant
κ(ω) = κ₀ + Σ_k κ_k · iωτ_k / (1 + iωτ_k)         Maxwell chain; κ' = Re κ, κ'' = Im κ
τ_k: two per decade from τ_min to τ_max = 10⁷ s,   τ_min = 10^⌊log₁₀(0.05/ω₀)⌋ s
κ_k = w_k Δκ,  w_k equal except halved at both ends,  Σ_k w_k = 1
Δκ = (2/π) φ κ₀ ln(τ_max/τ_min),  κ₀ + Δκ = κ_u
φ(d) = φ_bulk + φ_surf · d₀/d                     thin fibres lose more
G_s(T) = G_s(T_ref) (1 + α_G (T − T_ref));  effective stiffness tempco α_κ = α_G + 3α_L
θ₀(t) = Σ_e a_e E(t − t_e) + β_T (T_f − T_ref),   E(u) = ln(1 + min(u, τ_sat)/t_c)
tension stress ≤ σ_b  (σ_b drawn within the rated range; above it the fibre breaks)
```

- **The chain's own predictions are the reference.** The chain gives a
  nearly constant loss tangent κ''/κ' across its band, but not exactly φ. The
  Manual's tables and every test use the chain's exact κ'(ω) and κ''(ω), not
  the ideal constant-φ formulas. With this specification the loss tangent at
  T₀ = 330 s (τ_min = 1 s, K = 15 elements) is 0.978 φ, with ±2 % ripple over a
  factor of √10 in frequency. At T₀ = 1.8 s (τ_min = 0.01 s, K = 19) it is
  0.965 φ with ±4 % ripple. The first draft's chain (eight elements, one per
  decade from 1 s) gave 0.856 φ and 0.377 φ, because its τ_min was above 1/ω₀
  for the short period.
- **Anelastic after-effect and dispersion** follow from the chain without
  being written in separately: the zero keeps relaxing after a deflection
  step, and κ₀ < κ'(ω₀).
- **Kuroda bias.** For nearby source configurations, weak damping and a small
  period shift, differentiating Iω² = κ'(ω) + κ_g gives the fractional bias of
  a naive time-of-swing G as b_K ≈ (dκ'/d ln ω)/(2Iω²). For a broad,
  near-uniform chain and fibre-dominated stiffness, dκ'/d ln ω ≈ (2/π)φκ', so
  b_K ≈ φ/π. The specified chain gives 0.986 φ/π at 330 s and 0.993 φ/π at
  1.8 s. Inferring φ from a ringdown needs gas damping removed (vacuum, or a
  fitted γ_gas(P)).
- **Static versus swing stiffness.** Using the swing stiffness to reduce a
  deflection held for time t_d has a different error, (κ'(ω₀) − κ_eff)/κ_eff ≈
  (2/π)φ ln(ω₀ t_d) for a broad chain. For annealed tungsten (φ = 2×10⁻⁴) at a
  7 min period and 40 min swaps this is 0.05 %. For φ = 3×10⁻³ it is 0.7 %.
  Fully relaxed (t_d → τ_max) it is 7.7 φ at T₀ = 330 s and 11 φ at 1.8 s.
- **Log-creep is tensile and bounded.** Only hanging, re-loading (a change of
  tension) and knocks (including stop contacts) create θ₀ events. Torsional
  deflections create none: their after-effect comes from the Maxwell chain
  alone, so nothing is counted twice. Each a_e is signed and drawn from the
  datasheet range, scaled by the size of the event. E saturates at τ_sat
  (datasheet, about 10 days), so the creep is bounded by
  Σ_e |a_e| ln(1 + τ_sat/t_c), and events older than τ_sat fold into a constant
  offset. Re-hanging clears all events and puts the chain back in its
  zero-strain state. Annealing under load divides future a_e. Settling time is
  a resource that a player either spends or ignores.
- Temperature changes both the zero (β_T, thermal torsion) and the stiffness
  (α_κ). Both are seeded within spec.

### 4.3 Thermal network

The network is lumped: C_i Ṫ_i = Σ_j G_ij (T_j − T_i) + Q_i(t).

- **Nodes.** Far room air (exogenous and prescribed, §3.1) on each side of the
  bench. Local air next to the bench on each side, which is responsive: it has
  a finite capacity, is coupled to the far room, and is warmed by the observer
  and the pump motor. Each enclosure shell, split into left and right halves.
  Inner air, left and right. Fibre clamp. Each source mass. **Two face nodes**
  (front and back) for every mirror and vane, coupled by conduction through
  the thickness and by radiation and gas to their surroundings. A bolometer,
  sample or drop chamber where present.
- **Conductances** come from part material and geometry. Gas links depend on
  pressure: G_gas = G_cont G_mol/(G_cont + G_mol), with G_mol ∝ P and G_cont
  from the gas conductivity and the gap. Radiative links are linearised as
  4εσT̄³A about the current operating temperatures and re-linearised at every
  event and whenever a node moves by more than 2 K. Material data (C, k, G_s,
  α) are tabulated with temperature. The model is declared valid from 250 K to
  310 K for chapters 1–4. The liquid-air jacket (chapter 5) uses the same
  re-linearisation with property tables down to 80 K, and the full T⁴
  exchange on links across the jacket.
- **Heat inputs.** The lamp deposits (1 − R)t_w P_L on the illuminated face of
  the mirror or vane, and its housing warms the case side. The observer adds
  100 W to the local air node on their side. Other inputs are the pump motor,
  bake heater, thermostat, liquid-air jacket and the source-mass heater
  jackets. Hand handling adds a small ΔT to the handled part.
- **Source masses carry the room's history.** A 158 kg lead sphere has a time
  constant of about 3 h to room air. After the daily swing or a radiator cycle
  it differs from the inner case air by up to about 0.5 K. That difference,
  more than hand warmth, is the main swap-correlated heat source in WEIGH THE
  EARTH. The heater jacket changes a mass's temperature without moving it.
- **Outputs.** ΔT_h = T_inner,L − T_inner,R, which drives convection; each
  mirror's and vane's face difference ΔT_face, which drives radiometric force;
  the fibre temperature T_f; and every thermometer's node.

### 4.4 Gas: pressure, damping, convection, radiometric force

```
V Ṗ = −S_eff(P, valve, motor) (P − P_ult) + Σ_s A_s q_s(t) + Q_leak
q_s(t) = q₀,s · t₁ / (t_age,s + t₁)        outgassing per surface; t_age accrues only under vacuum
ρ = P M_air / (R T),  λ = λ_air(P, T),  Kn_j = λ / L_j
γ_gas = Σ_j (1/γ_mol,j + 1/γ_cont,j)⁻¹
γ_cont,j = c_j 6π η_air a_j r_j²   (body at arm r_j)   or   c_j η_air a_j³   (body on the axis)
γ_mol,j  = c_m P √(M_air/(R T)) A_j r_j²                or   c_m P √(M_air/(R T)) A_j a_j²
v_c = g β ΔT_h w² / (249 ν) · (1 + Ra_w/Ra_t)^(−1/2)      signed circulation velocity in the case gap
F_d(a, v) = 6π η_air a v (1 + 3 Re/16),  Re = 2 a |v| / ν ≥ 0     drag along v; odd in v
τ_conv = Σ_j σ_j r_j F_d(a_j, v_c)  +  h(Ra_w/Ra_u,e) Σ_j σ'_j r_j F_d(a_j, |v_c|) ζ_j(t)
Ra_w = g β |ΔT_h| w³ / (ν α_th)    (∝ P² |ΔT_h| w³ at fixed T);   h: 0 below Ra_u,e, → 1 above 10 Ra_u,e
ζ_j: unit OU, zero mean, correlation time w / max(|v_c|, v_fl),  v_fl = 1 µm s⁻¹
F_rm,j = 2 F*_j / (P/P*_j + P*_j/P),  F*_j = c_r A_j (ΔT_face,j / T) P*_j,  P*_j = λ_air(1 Pa)·1 Pa / (Kn_pk,j L_j)
```

- **Direction.** ΔT_h = T_inner,L − T_inner,R (§4.3) carries the sign:
  v_c > 0 is the circulation driven by a warmer left half. Reynolds number,
  Rayleigh number and the OU correlation time use speeds and magnitudes only;
  direction enters only through v_c in the steady drag. Zero flow is
  ΔT_h = 0: then v_c = 0, Ra_w = 0 and h = 0, so both torque terms vanish (the
  floor v_fl only keeps the correlation time finite where h is already zero).
  The steady torque is exactly odd in ΔT_h, so reversing a gradient, or
  moving the heater jacket to the other mass, reverses it with the same
  magnitude. The fluctuating term is even in ΔT_h and has zero mean.
- **Lengths and signs.** L_j is the smaller of part j's radiometric length and
  its clearance to the nearest wall. For a plate (mirror, vane) the
  radiometric length is its smaller in-plane face dimension, not its
  thickness, because the force arises from thermal creep along the face and
  around its edges; for a sphere it is the diameter. Every enclosure's
  datasheet prints its clearance to each issued part, and the issued cells give
  clearances no smaller than the part's radiometric length, so the face sets
  L_j. w is the gap of the innermost case. r_j is
  the part's moment arm. σ_j, σ'_j ∈ [−1, 1] are the seeded antisymmetry of
  the circulation at part j in that enclosure. Kn_pk,j is seeded in [0.1, 1]
  per part (Selden et al. measured a peak near Kn ≈ 0.1 for their vane). Each
  part's datasheet prints L_j, its arm, and the direction of its radiometric
  force: from the warmer face toward the cooler one.
- **Convection.** v_c is the conduction-regime circulation of a side-heated
  slot (the Batchelor profile's maximum, g β ΔT w²/(249 ν)), rolling over to
  boundary-layer growth above Ra_t ≈ 10⁴. Torque comes from drag on the
  suspended parts, weighted by how antisymmetric the flow is about the fibre.
  Because ν ∝ 1/P, the steady torque ∝ P at fixed ΔT_h. It follows ΔT_h and
  cancels in a symmetric swap unless ΔT_h is correlated with the swap.
  §9.2 (contract 3) gives the signed budget for the Cavendish bench, before and
  after mitigation.
- **Unsteadiness is fitted per enclosure.** A side-heated case circulates at
  any Rayleigh number. Ra_u,e is a seeded, enclosure-specific onset of
  *unsteadiness* (range 10⁴–10⁶ on the datasheet), not a stability threshold.
  Ra_w ∝ P²|ΔT_h|w³ when a face difference is held fixed (a warm part keeps
  its excess as the case shrinks), and ∝ P²w⁴ when a gradient is imposed
  (ΔT_h ∝ w). The tests check the two cases separately.
- **The radiometric force gets worse when pumping starts.** It ∝ P below P*
  and ∝ 1/P above it. With λ_air(1 Pa) ≈ 6.8 mm, P* = 6.8 mm·Pa/(Kn_pk L).
  For a 1 cm vane, P* lies between 0.7 and 7 Pa; for the BROWNIAN mirror
  (L = 2 mm, its narrower face dimension), between 3.4 and 34 Pa. Had L been
  the mirror's 0.15 mm thickness, the peak would lie at 45–450 Pa, so the
  choice of length is part of the specification, not a detail. A rotary pump
  alone (~1 Pa) leaves centimetre parts near their peak. The force acts
  wherever a face difference exists: lamp-heated mirrors and vanes, and faces
  near warm source masses. A pressure scan of the issued mirror and vane from
  1 Pa to atmosphere, at both ends of the Kn_pk range, is a suite test
  (§11.1); no card promises a peak pressure that the scan does not show.
- **Pump, valve and history.** The valve is open or closed, and the motor is
  on or off. With the valve closed, the vessel's pressure rises from leaks and
  outgassing while the pump keeps running. With the motor off and the valve
  open, the vessel also rises and oil backstreams, which raises q₀. Vibration
  comes from a running motor: through the floor always, and ten times more
  through the pumping line when the valve is open. Closing the valve reduces
  vibration; switching the motor off removes it. Venting resets t_age of the
  exposed surfaces to zero. Baking multiplies q₀ by a factor below one and
  advances t_age. Pressure, valve and motor state, and each surface's t_age are
  part of the lab state (§4.11).

### 4.5 Gravity

```
point pair:  F = G m M r⁻² (r/r₀)^−δ,  r₀ = 0.2 m       (potential V = −G m M r₀^δ r^−(1+δ) / (1+δ))
sphere pair: F_point(d) [1 + δ s(R₁/d, R₂/d)] + R₂       s tabulated by quadrature; remainder R₂ checked (§11.1)
sphere with hidden CoM offset Δ: a linear density gradient; exact to first order in Δ/R, O((Δ/R)²) remainder declared
rod / beam:  line-mass quadrature (Gauss–Legendre)
shells and cylinders: below
composition: body i feels an extra ε q_i a_⊥,src(r_i)
```

- G is the force constant at r₀: F(r₀) r₀²/(mM) = G exactly. At another
  separation r, a Newtonian reduction returns G (r/r₀)^−δ ≈ G[1 − δ ln(r/r₀)].
  Over the δ prior the standard size of that term is 5.6×10⁻⁴ |ln(r/r₀)|:
  0.007 % at the Cavendish r = 0.225 m and 0.1 % at r = 0.03 m. Every G card
  prints this allowance. A disagreement between papers 3 and 4 beyond their
  budgets is therefore a legitimate hint that δ ≠ 0.
- τ_g = Σ (r_i × F_i)·ẑ sums over every beam element and every source: source
  masses, the observer (70 kg point at the observer's position), and the
  building (a seeded fixed gravity-gradient tensor Γ in each room).
- **Shells and cylinders** are three different cases with three tests: the
  ideal spherical shell (interior force identically zero at δ = 0); the
  on-axis centre of a symmetric finite cylinder (zero force by symmetry, but
  not field-free); and a displaced point inside a finite cylinder, which has
  Newtonian end effects at δ = 0. The O(δ) perturbation is checked against
  direct quadrature with δ ≠ 0 at the actual aspect ratios and separations.
- **Composition (EQUIVALENCE).** The extra acceleration applies to each
  source's *gravitational* acceleration (Earth, Sun, laboratory masses),
  projected perpendicular to the local plumb line. The plumb line is the
  direction of Earth's attraction plus the centrifugal acceleration, and the
  coupling never applies to the centrifugal (inertial) term. Earth's
  attraction has a component of about 1.7×10⁻² sin 2λ m s⁻² perpendicular to
  the plumb line at latitude λ, fixed in the lab. The Sun's attraction
  (5.9×10⁻³ m s⁻²), projected, turns once a day. For a dumbbell of bodies A
  and B (mass m each, arm L/2), τ = η m a_⊥ (L/2) sin(φ − φ_s), with
  η = ε (q_A − q_B), and it has a 1φ dependence.
- **Gradients.** For an ideal slender horizontal dumbbell in a uniform
  symmetric gradient tensor, τ = ½ I (Γ_yy − Γ_xx) sin 2φ + I Γ_xy cos 2φ. At
  turntable angles 0/90/180/270° sin 2φ = 0 at every sample, so one quadrature
  is invisible. The turntable therefore steps by 45° (eight positions) or turns
  continuously. Opposed positions reject any even term from the 1φ estimate.
  Real beams carry higher multipole moments (q₂₁, q₃₁), seeded within the
  beam's spec, that couple gradients at 1φ; compensating masses null them.
- The **Newton calculator** in the Handbook returns τ/G, κ_g/G and F/G with
  δ = 0 for the geometry the player enters. It uses only entered (measured)
  dimensions, never the instance's true ones, and no hidden constant.

### 4.6 Seismic

The ground has a twist ψ and horizontal acceleration a_h. Each is a sum of
linear filters of white noise: a microseism resonator (f ≈ 0.15 Hz, Q ≈ 5,
seasonal amplitude), cultural broadband noise on a timetable (trams on weekdays
06–23 h, footsteps near the observer), pump vibration while the motor runs
(§4.4), and door events. An isolation stage is a spring and dashpot in
parallel driven by base motion. It transmits both with
H(f) = (1 + i f/(f_iso Q_iso)) / (1 − (f/f_iso)² + i f/(f_iso Q_iso)); the
damping term in the numerator limits isolation at high frequency. Two paths
reach the core: fibre-top twist ψ_g, and the torque Δm·(L/2)·a_h from beam
imbalance Δm. The filters that reach the core within its bandwidth are part of
the core's state (§4.11). Swing, bounce and tilt modes are not simulated
(§4.12). Two lessons follow. A suspension whose torsion frequency sits near
0.15 Hz rings with the ocean. A long period does not care about it.

### 4.7 Magnetism

```
B(r, t) = S_shield · [B_earth + B_steel(r) + B_tram(t)] + Σ_c I_c b_c(r)        |χ| ≪ 1
beam:     τ = (m_perm × B)·ẑ + Σ_j (r_j × F_j)·ẑ,   F_j = (χ_j V_j/μ₀)(B·∇)B
sample:   F = (χ V/μ₀)(B·∇)B + F_dust
F_dust = (m_ind·∇)B,  m_ind = (χ_d V_d/μ₀) B below B_sat,  M_s V_d B̂ above;  plus ∇(m_rem·B)
```

- An isotropic induced moment parallel to B gives no m × B torque. A beam
  torque needs a permanent moment, anisotropy, or a gradient force acting off
  the axis, which is what the equations above contain.
- With B = B_bg + I b(r), (B·∇)B = (B_bg·∇)B_bg + I[(B_bg·∇)b + (b·∇)B_bg]
  + I²(b·∇)b. The cross term is odd in I, like remanent dust. It does not flip
  when the sample is turned by 180°; remanent dust does. The magnetometer
  measures B_bg, and the Helmholtz pair nulls it.
- Intrinsic χ and unsaturated soft dust both multiply (B·∇)B. Reversal,
  rotation and a magnitude sweep below saturation therefore cannot separate
  them: those two terms have rank one. Two levers can. The electromagnet
  reaches about 1 T, above the dust's saturation field (about μ₀M_s/3 ≈ 0.7 T
  for iron particles), where the dust force grows like |I| while the
  diamagnetic force still grows like I². And acid etching removes a seeded
  70–95 % of the dust per cycle, so a clean-and-remeasure series gives a
  contrast with a bounded residual. Etching costs material, which changes V
  and must be re-measured.
- Handling a sample without gloves can add dust as Poisson events. Shields
  saturate in a strong field and need degaussing afterwards.

### 4.8 Light

The lamp power is P_L(t) = P₀(1 − e^{−t/τ_warm})(1 + drift + supply OU). A
window of transmission t_w (within spec) sits in front of the vane, and the
vane's illuminated face has reflectance R. The photon force at normal
incidence is F_ph = (1 + R) t_w P_L / c and is instantaneous. The illuminated
face absorbs (1 − R) t_w P_L, and the face nodes (§4.3) give ΔT_face, which
drives F_rm (§4.4) with the vane's thermal time τ_v = C_v/G_v.

For a short pulse of energy E after which the vane returns to its starting
temperature, integrating the heat balance gives ∫ΔT dt = (1 − R) t_w E / G_v.
The delayed gas impulse therefore survives as the pulse gets shorter. A
"ballistic" exposure much shorter than τ_v does not remove it when the balance
integrates over a time much longer than τ_v. Three observables do separate the
photon and gas impulses:

1. **Pressure.** Below P*, F_rm ∝ P. A series at 10⁻³–10⁻¹ Pa (diffusion
   pump) extrapolates linearly to P → 0.
2. **Reflectance.** F_ph ∝ (1 + R) and F_rm ∝ (1 − R). The issued vanes, one
   silvered (R ≈ 0.9) and one blackened (R ≈ 0.05), at equal arms on opposite
   ends of the beam, give two equations in two unknowns.
3. **Time.** The issued vane balance has T₀ ≈ 10 s and τ_v of 3–8 s. The
   instantaneous photon impulse and the delayed gas torque then give different
   swing phases, and a fit of both responses with the photo-recorder's
   bandwidth separates them.

Illuminating both faces of a symmetric vane cancels the photon force as well as
the gas force, so it is not a countermeasure. Each issued vane has one
illuminated face, so the light torque survives with a known sign.

The bolometer is a blackened node with heat capacity C_b and loss G_b.
Absorbed power is C_b dT/dt + G_b ΔT; C_b dT/dt alone is only the short-time
limit. A cooling curve gives only the time constant C_b/G_b. **Electrical
substitution** (a heater of known V·I from the standard cell and standard
resistor, on the same node) gives G_b from the steady rise, hence C_b, and so
calibrates *absorbed* watts. The heater and the beam deposit heat in slightly
different places; that inequivalence is a datasheet term with a stated
uncertainty.

Absorbed watts are not the watts that push the vane. Two further factors
connect them, and each has its own handle:

- **Common geometry.** The bolometer is a vane blank that mounts in the vane's
  own holder, behind the same window and the same aperture stop, which is
  smaller than both faces. Window transmission t_w and the intercepted
  fraction are then common to the bolometer and the vane, and they cancel. The
  lamp is monitored between alternating bolometer and vane runs (ABBA), so lamp
  drift cancels to first order.
- **Absorptance.** The power at the vane face is P_face = P_abs/α_b. The
  bolometer's absorptance α_b is a datasheet value with a stated standard
  uncertainty (blackened, 0.97–0.995, hidden draw within it). The vane's
  reflectance R is measured by catching the specularly reflected beam on the
  same bolometer: the ratio of the two readings gives R, and α_b cancels in it.
  The reflected path's geometric loss is a datasheet term.

The photon force is then F_ph = (1 + R) P_face / c, and the worksheet carries
α_b, the substitution term, the reflected-path loss and the lamp drift as
named budget terms.

### 4.9 Drop chamber (contract 13, deferred)

An oil drop of radius a(t) sits between plates at spacing d and voltage V, in
air at pressure P. z is up, and E_z = ±V/d by plate polarity.

```
C(a, P) = 1 + Kn (A + B e^{−b/Kn}),  Kn = λ/a          Millikan–Cunningham slip, valid for Kn ≤ 1; A unknown (Handbook gives a rough value)
m_eff = (4/3) π a³ (ρ_oil − ρ_air)                       buoyant mass
dz = v_d dt + √(2D) dW,   v_d = C (q E_z − m_eff g) / (6π η_air a) + u_conv(z, t),   D = k_B T C / (6π η_air a)
ȧ = −k_ev(oil, T) / a,  until a < a_min and the drop is lost
q jumps by ±e at a Poisson rate ∝ the ionising source strength
```

The white noise is in the position equation, so the displacement over Δt has
standard deviation √(2DΔt). u_conv is an upward chamber flow driven by lamp
heating through the thermal network. Readout is the time at which the drop
crosses reticle lines, timed by hand (reaction jitter σ ≈ 50 ms) or by
photo-recorder. Crossings are first-passage times, and crossings missed
between integration steps are restored with the Brownian-bridge crossing
probability. Several integer charge clusters can fit a submultiple of the
quantum; observed single-unit jumps (a weak source and long watches) resolve
it. The recovered e is validated against time-step refinement, including missed
crossings.

### 4.10 Readout and clock

The lamp and scale stand on the bench pier. The reading is x = D tan 2(θ − ψ),
where ψ is the pier's own (unisolated) twist. A reading is the spot centroid
averaged over the device's fixed exposure t_e, with three noise terms:

- **photon:** σ_ph² = σ₀² P_ref t_ref / (P_L t_e). It is set by the photons
  collected, so N short exposures average to the same as one long one;
- **scale:** a fixed pattern by scale position, which repeats at the same
  position and does not average down;
- **air:** σ_air, correlated over τ_air ≈ 1 s along an open lever path; it grows
  with the temperature gradient along the path, and an enclosed tube removes
  it.

Each reading device has a maximum rate: the eye at the case or through the
telescope, one reading per 10 s with t_e = 1/2 s; the photo-recorder, up to
8 Hz with t_e = 1/64 s (15.6 ms). Exposures and sample periods are dyadic
fractions of a second, so that they fall exactly on the lab's dyadic sub-grid
(§4.11). The exposure average reduces the recorded variance of a fast
oscillation by the factor |sinc(π f t_e)|², a loss of 2.5×10⁻⁴ at 0.56 Hz and
1/64 s. With the
lamp off, the channel reads "no reading". A brighter lamp reads better and
heats the mirror more (§4.3, §4.4). Reading at the case puts the observer's
heat and mass beside the balance; the telescope and the photo-recorder avoid
that. The fixed reference mirror on the case gives a second spot through the
same optics, which measures the readout floor.

The clock reads t_c = t(1 + ε_clk) + w(t), where w is a random walk. One clock
model serves everything: schedules run on clock time, displayed timestamps are
clock time, and the daily time signal is an event at true time logged in clock
time.

### 4.11 Lab state and integration

**Lab state.** The lab has one absolute clock and one continuous state: the
thermal nodes, θ and θ̇, the anelastic coordinates, creep events, pressure,
valve and motor states and outgassing ages, exogenous process states, pending
events, instrument biases and calibration records. The noise index is implied
by the clock. Waiting and fast-forward cost calendar days and propagate the
whole state on the lab grid, step by step, exactly as a recorded run would
(see *Path consistency* below). Stopping a scheduled block keeps every
completed sample and cycle and leaves the lab at the stop time. A save is a versioned event log (schedules, hardware changes,
metrology, stops) with a checkpoint of the full state at every hardware change
and every game-day. Recorded samples are stored in IndexedDB.

**Lab grid.** Each bench has a fixed integration grid Δ, chosen when it is
assembled: the largest power of two in seconds not above min(T₀/40, 1 s).
That is 1 s for the Cavendish and SPRING benches, 1/32 s for the BROWNIAN
mirror (T₀ = 1.8 s) and 1/256 s for drops. Recording choices never change it.
Each grid cell is refined, only where an observation needs it, by a fixed
dyadic tree down to Δ/2¹⁰.

**Event timing.** Schedules are written in clock time (§4.10) and converted to
true time. Two kinds of event are treated differently:

- **Actions** change the system matrices or the forcing: swaps, heater and
  lamp switching, valve and motor, hardware changes, knocks. An action takes
  effect at the nearest grid point, so A is constant within every cell. The
  shift (at most Δ/2) is logged, and the suite shows that its effect on the
  fitted quantities is below a tenth of par u.
- **Observations** change nothing. An exposure starts at the nearest node of
  the finest dyadic level (a shift of at most Δ/2¹¹, under 0.5 ms at Δ = 1 s)
  and lasts exactly the device's t_e, which is a whole number of finest-level
  nodes. The eye's 1/2 s exposure on a 1 s grid and the photo-recorder's 1/64 s
  exposure on any grid are therefore delivered exactly.

**Path consistency.** The core state includes a per-cell exposure integrator
J_n = ∫ θ dt over cell n, reset at each grid point, so every grid step draws
(x_{n+1}, J_n) jointly from x_n, whether or not anything is recorded. The grid
path is canonical: it is produced by the same steps with the same keyed
normals (§2.4) in a recorded run, an unrecorded wait and a fast-forward, so
everything after the wait is identical too. There are no long noise steps: a
single draw across many cells would not equal the composition of the grid
draws, so fast-forward walks the grid (cost in *Performance* below).
Observations inside a cell come from the exact Gaussian bridge of the linear
system: given (x_n, x_{n+1}, J_n), the midpoint state and the left half's
integral are drawn from their conditional distribution with normals keyed by
the node's dyadic address, the right half's integral is the remainder, and the
refinement recurses only down the branches an observation needs. A node is a
function of its ancestors and its own keyed normals, so it does not depend on
which other nodes were observed, and adding a sensor changes no existing
reading. An exposure's mean is the sum of its nodes' integrals divided by t_e;
the read noise of §4.10 is added with its own key.

**Core and forcing in one linear system.** The core is dx = (A x + B u) dt +
Σ_j L_j dW_j. Every forcing state that reaches the core within its bandwidth
is part of x: the isolation stage, the microseism resonator, the ground-twist
filters, the inner-air ΔT_h process, and the per-cell exposure integrator
J_n (below; it is not Hurwitz, so its step uses substep composition). Their
fluctuations between grid points are therefore integrated exactly. Slow drivers
(room temperature, schedule-driven heat) stay exogenous with a first-order
hold. The suite shows, by halving the forcing grid, that the hold error in the
fitted period, lock-in amplitude and variance is below a tenth of the
contract's par uncertainty.

**Exact steps.** Coordinates are nondimensional (θ in units of √(k_BT/κ₀),
time in units of 1/ω₀). Φ = e^{AΔ} by Padé-13 with scaling and squaring.
For each bath j, the process covariance is Q_j = Σ_j − Φ Σ_j Φᵀ, where Σ_j
solves A Σ_j + Σ_j Aᵀ + L_j L_jᵀ = 0 (Bartels–Stewart). This is exact for
constant A and stable for any step. Where A is not Hurwitz or Σ_j is
ill-conditioned, Q_j is built by substep composition,
Q(2Δ) = Φ(Δ) Q(Δ) Φ(Δ)ᵀ + Q(Δ), from a step short enough for Van Loan's block
exponential, whose adjoint block grows with Δ. Each Q_j is symmetrised, its
eigenvalues are checked against −10⁻¹² tr Q_j, and it is factored by
eigendecomposition with negative round-off clipped and logged.

**Per-bath sampling.** x_{n+1} = Φ x_n + Γ u_n + Σ_j C_j w_{j,n}, with
C_j C_jᵀ = Q_j and w_{j,n} the counter-based normals of §2.4. The gas bath
scales with T_gas and the fibre bath with T_f, separately. A temperature change
that leaves A fixed rescales one C_j. A change that alters stiffness, drag or
conductance changes A, and everything is recomputed.

**Cache.** The key holds the bench topology, I, κ₀, every κ_k and τ_k, κ_g and
Δ at full double precision, and γ_gas on a log grid of ratio 1 + 10⁻³ (with an
absolute floor at the bench's vacuum-limit γ). Stiffness and inertia are never
quantised: a 10⁻⁴ frequency error accumulates 0.63 rad of phase over 1,000
cycles. γ_gas moves the period only at O(1/Q²). The suite compares estimated
quantities (period, lock-in amplitude, variance), not matrices, against an
uncached finer calculation across a pump-down and a set of source swaps.

**Instrument states.** An unstable configuration (beam on a stop), lamp off,
zero gradients, a broken fibre and an off-scale spot are explicit states, each
with a channel status.

**Spectra.** The simulator produces samples. The analysis PSD is that of the
sampled, exposure-filtered record. Test references use
S_rec(f) = Σ_n |H_exp(f + n f_s)|² S_cont(f + n f_s): the continuous one-sided
PSD per Hz, filtered by the exposure and aliased by the sampling. An exact state
transition alone does not make a sampled spectrum independent of cadence.

**Performance.** A disposable timing (Node 26, i7-10750H) of the bare step loop
(ten-state dense transition, triangular noise factor, ten Gaussian draws)
ran 86,400 steps in 42 ms median. That excludes exponentials, physics,
sampling, the worker boundary and charts. Targets on a reference browser
(current Chrome, 2020 laptop), including allocations, storage and rendering:

- one game-day of WEIGH THE EARTH (Δ = 1 s, about 86,400 steps, about 17
  states) in ≤ 300 ms warm;
- a cold-cache pump-down with 200 cache misses in ≤ 1 s;
- one game-day of the BROWNIAN mirror (Δ = 1/32 s, 2.8×10⁶ steps, about 23
  states) in ≤ 10 s, streamed and cancellable. This is a feasibility-spike
  target (§12), not a slice requirement.

Because waits walk the grid, these are also the costs of waiting: a 20-day
WEIGH THE EARTH calendar spent entirely in waits costs at most 6 s, and a
BROWNIAN wait of a day to let transients settle costs up to 10 s, streamed.
Slow exogenous room processes run on their own fixed 60 s grid with their own
keys, so a lab with no bench assembled walks only that grid.

Only recorded channels are stored, at their instrument's rate, as Float64. The
display is decimated (min/max per pixel), and analysis always uses the stored
samples. The BROWNIAN spot at 8 Hz is 5.5 MB per game-day. Per-run storage is
capped at 256 MB with a warning. Runs stream in bounded blocks of ≤ 8 ms per
frame and can be cancelled; cancellation keeps the samples recorded so far.

### 4.12 Declared simplifications

- There is one torsional degree of freedom. Swing, bounce and tilt modes are
  absent, and their effect enters only as tilt × imbalance torque. Stops keep
  |θ| ≤ 0.03 rad, and gravity is linearised at the operating point. The
  residual against full nonlinear RK4 is checked (§11.1).
- The thermal model is a lumped network with no spatial fields, valid from
  250 K to 310 K except where §4.3 says otherwise. Convection is a drag law on
  a conduction-regime slot flow with a fitted roll-over and a fitted onset of
  unsteadiness per enclosure. The radiometric force is a phenomenological law
  with correct limiting scalings. Their order-one coefficients are seeded per
  part and per enclosure.
- Gas and material properties are macroscopic and tabulated with
  temperature. Hidden constants enter only where listed in §2.1.
- Magnetism uses |χ| ≪ 1 and dipole and gradient approximations. Light is
  geometric at normal incidence. There are no tides, no relativity and no
  Coriolis forces. Earth's rotation appears only through the plumb line and
  the Sun's apparent motion.
- System matrices are piecewise constant between events and re-linearisations.
  Forcing filters within the core's bandwidth are part of the core state; only
  slow drivers use a first-order hold.
- A source mass's density non-uniformity is a linear gradient, represented to
  first order by a CoM offset.

## 5. Disturbances and countermeasures

| enemy | physical source | signature in the record | countermeasures | dominant in |
|---|---|---|---|---|
| convection | room gradient, radiator, observer, lamp, source masses that differ from the case air → ΔT_h | drift and wander correlated with a differential thermocouple; noise rises with HVAC; a swap-correlated offset that tracks the mass–case temperature difference | nested and conductive enclosures; remote reading and remote mass moves; equilibrated masses; the heater-jacket control at fixed positions; a smaller apparatus (unsteady part only) | 3, 4 |
| seismic | microseism, trams, footsteps, pump | ringing at f₀ when f₀ is near 0.15 Hz; daytime excess; bursts | long period; isolation stage; balanced beam; night runs; motor off | 11, 12 |
| magnetic | Earth, steel, trams, coils; impurity moments, dust | effects odd or even in current; schedule-locked transients; changes after handling | non-magnetic parts; gloves and etching; μ-metal; Helmholtz null; reversal, rotation; saturation above 0.7 T; clean-and-remeasure | 6 |
| radiometric gas | ΔT_face × P·Π(P/P*) | grows as pumping starts and peaks at the part's P*; lags the lamp by τ_v; larger on black faces | high vacuum (not rough); extrapolation to P → 0 in the molecular regime; silvered/black vane pair; time-resolved fits | 7 |
| creep / anelasticity | Maxwell chain plus bounded tensile log-creep after events; tempco | the zero keeps relaxing after swaps; period-derived κ ≠ static κ; two methods disagree | quartz or annealed fibres; settling; small deflections and null methods; measuring φ by ringdown; comparing methods | 2, 5 |
| Brownian | FDT noise of every dissipative element | variance of the centred angle k_BT/κ₀; resonance on a readout floor, with structural low-frequency power | as an enemy: higher Q, cold, longer integration, modulation away from f₀; as a signal: low Q (gas damping) for short correlation times | 11 (enemy), 12 (signal) |
| always present | readout noise, instrument biases, clock rate, geometry | fit residuals; calibration offsets | a brighter lamp vs heating; an enclosed lever; two-standard calibrations; the time signal | 1 |

## 6. Screen

One screen. It is dark, with an instrument-maker's palette: brass lines, ink
traces, and a spot of lamplight. The look is original and borrows no assets.

```
+--------------------+------------------------------------------+-------------------+
| CONTRACT           | BENCH                                    | LOGBOOK           |
| deliverable & form |  side + top views; slots; click a part:  |  runs (id, notes) |
| prior support, R₀  |  datasheet, cost, your measured values   |  worksheet:       |
| calendar, fee      |  ROOM PLAN inset: door, radiator, vent,  |   name = expr     |
| memos (opt-in)     |  bench, observer, telescope, pump        |   value ± u unit  |
| HANDBOOK · SHOP    |  instruments placed as channels          |   budget per term |
+--------------------+------------------------------------------+-------------------+
| SCHEDULE  masses │ observer │ lamp │ pump/valve │ coil │ turntable │ measure │ repeat×N |
+--------------------------------------------------------------------------------------+
| STRIP CHART  spot · T_inner · ΔT_case · P · B · events     cursors · tools ▾ · zoom  |
+--------------------------------------------------------------------------------------+
| ▶ run ■ stop ⏭ next event  speed ━━━ │ day 4 14:20 │ calendar 12/30 d │ grant 340 │ PUBLISH… |
+--------------------------------------------------------------------------------------+
```

- **Schedule.** Lanes of timed actions with repeat blocks, for example
  `repeat 8 × [masses A; wait 40 min; masses B; wait 40 min]`. Moving masses
  by hand puts the observer in the room. Metrology actions cost time. "Next
  event" skips to the next scheduled action. Stopping a block keeps its
  completed cycles.
- **Channels.** Only installed instruments are recorded. Nothing unobservable
  is shown, and there is no "true θ". Each channel shows its status (no
  reading, off scale, on stop).
- **Career wall.** Contracts by chapter. For each constant, all of the
  player's papers on it are drawn as intervals, which is the player's own
  consistency plot. It also shows standing, lab days, grant and completion
  counts.
- **Teaching bench** is a toggle on the contract card (§2.5).
- The event log and checkpoints are saved in localStorage and recorded samples
  in IndexedDB. Export bundles both with the engine version. WebAudio adds a
  clock tick and a tram rumble, off by default.

## 7. Analysis bench and logbook

The strip chart's tools act on a selected window and produce numbers and new
channels:

- cursors (Δt, Δy, window mean)
- overlay of two records on a common time origin, and their difference
- turning points (times and values of extremes; for the Gauss/Cavendish
  equilibrium by hand)
- fit: constant, polynomial ≤ 3, exponential settle, damped sinusoid + drift,
  and on a PSD a resonance + structural low-frequency term + floor. It reports
  parameters with their joint covariance, χ²_ν and a residual channel.
- synchronous average (lock-in): referenced to a schedule lane. Gives
  per-cycle demodulated values and their per-cycle difference, mean ± SE from
  cycle-to-cycle scatter with the lag-1 correlation shown, and optional ABBA
  weights. ABBA cancels an additive linear drift under balanced timing; it
  cannot cancel a fresh loading transient in each cycle.
- spectrum: Welch PSD, one-sided per Hz, with segment length, window, and
  cursors
- block averaging: SE against block length (the Flyvbjerg plot), on any
  channel, including derived ones such as the squared centred angle. This is
  how the player discovers that 10⁵ correlated samples are not 10⁵
  measurements.
- regress against other channels (coefficients with covariance, residual
  channel)
- channel arithmetic, histogram with a Gaussian overlay

**Worksheet.** Cells hold `name = value ± u [unit]` or `name = expr`. Units are
checked. Uncertainty propagates to first order, and Monte Carlo is available
for nonlinear cases. Correlations between derived cells come from shared
sources and from imported joint covariances. Each result shows its uncertainty
budget term by term. The player can add explicit systematic allowances ("creep
≤ 0.3 %") as cells of their own. Tool results enter the worksheet with their
*formal* u. The game never computes the deliverable and never adjusts a u. The
analysis belongs to the player. Calculators (Newton, coil field, moment of
inertia, Stokes/Cunningham) write their results into the worksheet as
functions of the measured inputs.

## 8. Publication and scoring

`docs/scoring.md` has the derivations.

### 8.1 Forms (preassigned per contract)

- **Value** — for quantities whose prior has no atom (G, k_B, e, c, χ, κ, I,
  apparatus observables): μ ± u, where u is the standard uncertainty (1σ).
- **Null** — for δ and η, whose priors have an atom at zero. Two parts, both
  required: class probabilities (p₋, p₀, p₊) for x < 0, x = 0 and x > 0; and
  X ≥ 0, a 95 % upper bound on |x|, where X = 0 is allowed.
- **Category** — for RETRACTION's mechanism: probabilities over the listed
  mechanisms.

The card fixes the form, and the player does not choose it. A contract with
several quantities (EQUIVALENCE's two pairs, BISMUTH's two samples) scores the
mean of their D. A contract that asks for an independent method (SMALL
BALANCE, TIME OF SWING, RATIO OF UNITS, CHARGE) scores
½ D(constant) + ½ D(apparatus observable), where the observable is named on
the card and depends on the hidden instance of that apparatus. A paper draws
on worksheet cells. Publication is final. One erratum is allowed after a
retraction notice (§8.3).

### 8.2 Score ("decimals")

Every form scores a paper *against the prior-only report on the same truth*:
D = s(report, x) − s(R₀, x), where s is a proper score for the form and R₀ is
the best report that the printed prior alone supports. R₀ is fixed per
contract and printed on the card.

```
value:     D = log₁₀(σ_P/u) − (z² − z_P²)/(2 ln 10),   z = (x − μ)/u,  z_P = (x − m_P)/σ_P
class:     D = (Σ_k (π_k − o_k)² − Σ_k (p_k − o_k)²) / B₀,   o = indicator of the true class,  B₀ = 1 − Σ_k π_k²
bound:     D = g(X₀) − g(X) − 20 · [max(0, g(y) − g(X)) − max(0, g(y) − g(X₀))],   y = |x|,  g(v) = log₁₀(v + X_c)
null:      D = D_class + D_bound
category:  as class, over the mechanisms
```

m_P and σ_P are the prior's mean and standard deviation (the best Gaussian
prior-only report), π the prior class probabilities, and X₀ the prior's 0.95
quantile of |x|.

- **Proper.** The value score is the base-10 Gaussian log score, which for any
  belief with finite variance is maximised in expectation by reporting the
  belief's mean and standard deviation. The class score is an affine Brier
  score, strictly proper and bounded. The bound score is a generalised
  piecewise-linear quantile score with a strictly increasing g, strictly
  proper for the 0.95 quantile of y *including* when y has an atom at zero,
  and finite there. The null score is a sum of proper scores for different
  quantities, so it is proper for the pair. Subtracting s(R₀, x), which
  depends only on the truth, changes none of this.
- **Zero means "no better than the prior", paper by paper.** R₀ scores
  exactly 0 in every universe. For *any* belief Q the player holds after any
  data, R₀ is one of the reports the form allows, so the report that is
  optimal under Q has E_Q[D] ≥ 0, with equality only if that report is R₀.
  Skipping scores 0. So publishing the honest report never has lower expected
  score than skipping, *conditional on whatever the data showed*, and
  selective skipping or early lock cannot raise expected ΣD. (An earlier
  version normalised only the prior expectation; then data that moved δ's null
  probability from 0.6 to 0.4 left even the optimal report at an expected
  −0.18 class and −0.05 bound decimals, and skipping paid. Under the relative
  score the same report expects +0.11 and +0.03.)
- **Constants.** G: m_P = 6.92×10⁻¹¹, σ_P = 2.00×10⁻¹¹, so a 1 % paper scores
  1.46 + (z_P² − z²)/(2 ln 10), and a 0.1 % paper one decimal more. δ:
  X_c = 10⁻⁶ (one tenth of the smallest nonzero prior magnitude),
  X₀ = 1.47×10⁻³. η: X_c = 10⁻¹², X₀ = 7.9×10⁻⁹. Class: B₀ = 0.56 for δ
  (prior 0.2/0.6/0.2) and 0.465 for η (0.15/0.7/0.15). The suite recomputes
  each constant from the prior by quadrature.
- **Range.** Every form is bounded above and below over the printed prior.
  D_class ≤ 1.86 (δ). D_bound ≤ 5.9 for δ and ≤ 11.0 for η; these maxima
  occur in universes near the top of the prior, where R₀'s bound is badly
  exceeded and a measured bound is credited for it. That is universe luck,
  and the reveal shows it beside the intended bot's D (§8.4).
- **What the old rules allowed, and why it is gone.** Publishing 0 ± (tiny)
  on a null contract scored without limit when the truth was exactly zero, and
  the old erratum substitution capped the loss when it was not. A bound with
  posterior null probability p had expected score with leading term
  (20p − 19) log₁₀(1/X), which diverges as X → 0 once p > 0.95. Null contracts
  now have no value form, the bound score is finite at X = 0, and no score is
  ever replaced. A no-data X = 0 on δ has expected D_bound = −14.6 (−12.3 on
  η), and a no-data p₀ = 1 has expected D_class = −0.43.

### 8.3 Retraction notices, errata, and what is revealed when

- **Notices.** Each part of a paper has its own failure rule. Value:
  |z| > 3. Class: the true class had p < 0.003. Bound: y + X_c > 2(X + X_c).
  A paper draws **one** notice if any of its parts fails, and the notice says
  only "a later measurement contradicts your paper". It does not say which
  part failed or how many did, and the fine is the same either way, so the
  disclosure is one bit per paper (§2.5). The part-by-part diagnosis is shown
  at the reveal (§8.4). The rules are rules, not probabilities. For non-Gaussian errors the false-alarm rate
  of |z| > 3 is not 0.27 %, and a 95 % bound says nothing universal about the
  chance of exceeding 2X.
- **Scores are never replaced.** A notice costs a fine from the grant and
  opens one erratum. The paper keeps its own D. The erratum is a separate
  recovery record (§8.5): corrected, withdrawn or abandoned. Its D is shown at
  the reveal in its own column and never enters ΣD.
- **Before lock** the player sees only `{standing, claimed}`. Claimed is
  log₁₀(σ_P/u) for a value, and g(X) and the class probabilities for a null;
  it is a function of the report alone. The
  scored terms stay sealed until career lock, so the truth cannot be recovered
  from the score. The leak is one bit per paper and one per erratum along one
  forward-only history (§2.5).
- **Incentive from the fine.** If a retraction cost C decimals, an honest
  Gaussian forecaster's best u would be s* = u/σ = 1.014 (C = 0.5), 1.026
  (C = 1) or 1.061 (C = 3), from the exact first-order condition in
  `docs/scoring.md`. The fine is cash, not score, so its worth in decimals
  depends on what the cash buys later. The career bots measure it (§11.3).
  Fees do not depend on claimed precision, so cash never rewards a small u,
  and no path through a notice ends with more cash than the same paper
  standing (§8.5).

### 8.4 Career lock and the reveal

The player locks the career when they choose, or when the last contract
closes. Unpublished contracts score 0 and are listed as "not attempted";
subcontracted ones score 0 and are listed as such. The game reveals `saveSeed`
and checks it against the commitment.

- The career score is ΣD over original papers. Beside it: the completion count
  (published, standing, corrected, withdrawn, skipped, not attempted), lab
  days and grant spent, and the ledger's branch and query counts.
- For every paper: truth, D, and the form's diagnostic: z for a value; the
  ratio (y + X_c)/(X + X_c) for a bound; the probability given to the true
  class. The Committee also runs the intended bot in the same sealed universe
  at lock and shows its D, so the luck of the universe is visible.
- A calibration display: z against N(0, 1) with binomial bands, the bound hit
  rate against 95 % with its interval, and class reliability. With a handful
  of papers this illustrates one career; it is not a test.
- The reveal keeps each paper's clocks, units, uncertainty budget and
  intervention notes, and draws the record that exposed a culprit beside the
  original suspect record. A countermeasure that produced a clean null is as
  much a result as an extra decimal.

A new career draws a new universe.

### 8.5 Economy as state transitions

Money is held in two kinds of account. **Cash** is the lab's own: fees come
in, fines and the player's own purchases and rent go out, and it carries
across the career. An **allowance** is issued to one contract or one erratum,
is spent before cash on that contract's rent and purchases, cannot pay a fine
or be transferred, and lapses when that contract or erratum closes. Parts
bought from an allowance are on loan: they can be installed only on that
contract's bench and return to stores at close, and their resale credits the
allowance, not cash.

| state | event | next state | cash |
|---|---|---|---|
| open | publish | published | + fee F_c |
| published | stands | closed | — |
| published | notice (next lab day) | erratum open | − fine f_r |
| erratum open | erratum stands | corrected | — |
| erratum open | erratum draws a notice | withdrawn (closed) | − f_r |
| erratum open | player declines, or the erratum window ends | abandoned (closed) | — |
| open | subcontract | skipped: Bureau value issued | — |
| open | calendar ends unpublished | skipped: Bureau value issued | — |
| any | career lock | closed; unpublished = not attempted | — |

- **Time.** Each contract has calendarDays. Lab days pass only through
  schedule actions, waits and runs; analysis and the worksheet take no lab
  time. Room rent is charged per lab day.
- **Notices and the erratum window.** `judge()` runs at publication; a notice,
  if any, arrives at the start of the next lab day. The erratum then has its
  own window of ⌈calendarDays/2⌉ lab days from the notice, independent of the
  original calendar, so a paper published on the last day has the same
  recovery time as one published on the first. Other open contracts' calendars
  keep running meanwhile; the lab is one lab.
- **Allowance (the stipend).** When a contract opens, it receives an
  allowance of R_min: the cost of the cheapest viable apparatus beyond the
  issued parts, plus room rent for 1.5 × par labDays, plus one replacement
  fibre. When an erratum opens, it receives an allowance of rent for
  ½ × par labDays plus one replacement fibre. This guarantees recovery after a
  breakage, a wasted grant or a failed erratum without ever refunding a fine.
- **Fines and debt.** A fine always comes out of cash. If cash is short, the
  balance becomes a debt that is repaid from later fees before they reach
  cash. A corrected erratum pays no fee; it is a record for the reveal.
- **Cash dominance.** For any sequence of later actions, a paper that draws a
  notice leaves cash lower by f_r per notice than the same paper standing,
  and no allowance or loaned part survives its contract. A deliberate
  retraction therefore never buys equipment. The career bots test this near
  the allowance floor as well as with a large balance (§11.3).
- **Parts.** Resale at 50 %. Broken parts are not refunded; replacements cost
  the shop price.
- **Subcontracting is free.** The Bureau's value enters the Handbook as
  truth + N(0, u_ref) with u_ref stated, drawn independently at each issue.
  A player who uses it must carry u_ref.
- **Unlocks.** Shop items unlock by chapter, not by success: the basement at
  chapter 3, the diffusion pump at chapter 3, the vault at chapter 5. A career
  that subcontracts everything earlier still unlocks them. Chapters open when
  the previous chapter's non-★ contracts are each closed or skipped.
- **No dead ends.** Every state is reachable from the UI with an empty
  inventory, and skipping, selective skipping or early lock cannot raise
  expected ΣD over honest publication, conditional on any data (§8.2). Both
  are tested (§11.3–11.4).

## 9. Contracts

### 9.1 Definition format

```js
export default {
  id: 'weigh-the-earth', chapter: 2, order: 1, title: 'WEIGH THE EARTH',
  brief: `…html…`,                       // the what, the deliverable, the prior support, the δ allowance
  deliverable: { symbol: 'G', unit: 'm^3 kg^-1 s^-2', form: 'value',
                 prior: { kind: 'log-uniform', lo: 4e-11, hi: 11e-11 },   // the reference report R₀ is derived from it (§8.2)
                 truth: 'G' },            // a key into the sealed universe, resolved only by judge()
  room: 'ground', calendarDays: 20, fee: 300,
  issued: ['case-wood-L', 'lead-158kg', 'lead-158kg', 'mass-heater-jacket', 'mass-heater-jacket',
           'pulley-remote', 'beam-pine-1.86', 'balls-lead-0.73', 'fibre-w-annealed-0.37mm-1m',
           'lever-scale', 'thermo-hg', 'thermocouple-diff-mass-case', 'thermocouple-diff-case'],
  shop: ['inner-copper', 'foil-shield', 'telescope', 'cathetometer', ...],
  memos: ['…', '…', '…'],                 // progressively stronger, opt-in (§9.3)
  enemy: 'convection',
  bots: { intended, naive, algebra, expert, diagnose,          // async (lab: LabAPI) => publication
          exploits: { priorOnly, recycle, subcontractRef, deliberateRetraction,
                      retractionNearFloor, selectiveSkip, earlyLock } },
  ablate: ['convection'],                 // test-only simulator causation check
  discriminate: [['warm-masses', 'r-miscalibrated']],   // culprit pairs with similar first records (§11.3)
  par: { decimals, labDays, grant },      // set on the dev seeds; accepted on fresh acceptance seeds (§11.3)
};
```

### 9.2 Campaign

Each entry gives the contract's deliverable, its dominant enemy, and what the
player must find. ★ marks an optional contract.

**Chapter 1 · The bench** (ground floor)

1. **SPRING.** Deliverable: κ of the issued tungsten fibre at its free period,
   referred to 20.0 °C. Enemy: type-B terms.
   - The period fit's formal error is read-noise dominated, and it is the
     smallest term in the budget. The type-B terms set u: the caliper (I of the
     calibration bar), the clock rate, the temperature coefficient and the
     observer's warmth.
   - Calibrate against two gauge blocks and the time signal, and read with
     the telescope.
   - Bench: tungsten as drawn, 25 µm × 0.40 m (κ ≈ 1.53×10⁻⁸ N m rad⁻¹, rated
     1.5 GPa); brass bar 50 g × 100 mm (I = 4.17×10⁻⁵ kg m²); T₀ ≈ 328 s. The
     50 g load stresses the fibre to 1.0 GPa, inside its rating.
2. **LOADED BEAM.** Deliverable: I of the client's irregular beam. Enemy:
   drift between runs.
   - Use the added-mass method, I = ΔI·T₁²/(T₂² − T₁²). It assumes both runs
     share their stiffness and that ΔI is known; frequency-dependent
     stiffness, creep and temperature make it an approximation.
   - Report the uncertainty of T₂² − T₁² before dividing by it.
   - Re-loading triggers tensile creep (§4.2), so settle first. ABBA cancels
     linear drift under balanced timing but not a fresh loading transient.

**Chapter 2 · Gravity**

3. **WEIGH THE EARTH.** Deliverable: G (value), with a Cavendish-scale bench
   issued. Enemy: convection from source masses that differ in temperature
   from the case.
   - *Signal.* 2 × 158 kg lead at r = 0.225 m from 0.73 kg lead balls on a
     1.86 m pine beam: ±2.83×10⁻⁷ N m in the open universe with
     G = 6.67×10⁻¹¹. I ≈ 1.35 kg m². The fibre is annealed tungsten,
     0.37 mm × 1 m (κ ≈ 3.0×10⁻⁴ N m rad⁻¹, T₀ ≈ 7 min, load stress 160 MPa
     against a 600 MPa rating). Deflection ±0.94 mrad.
   - *Convective torque budget* (§4.4 law; case gap w = 5 cm; balls of radius
     2.5 cm; both ends fully antisymmetric, σ = ±1):

     | ΔT_h across the inner air | v_c | torque | share of the signal |
     |---|---|---|---|
     | 0.1 K | 2.2 mm s⁻¹ | 8.4×10⁻⁸ N m | 30 % |
     | 0.01 K | 0.22 mm s⁻¹ | 4.0×10⁻⁹ N m | 1.4 % |
     | 0.001 K | 22 µm s⁻¹ | 3.6×10⁻¹⁰ N m | 0.13 % |
     | 0.0003 K | 6.7 µm s⁻¹ | 1.1×10⁻¹⁰ N m | 0.04 % |

     A constant ΔT_h cancels between swaps. What biases G is the part that
     follows the swap. Masses that differ from the case air by up to 0.5 K
     (they lag the room by about 3 h) drive ΔT_h through the case wall with a
     seeded coupling of 1–3 % in the wooden case. That is 5–15 mK and a
     0.7–2 % bias, against a par near 0.5 %. The copper inner case with foil
     cuts the coupling about thirty-fold (≤ 0.07 %). Masses left to
     equilibrate to within 0.05 K, checked with the mass–case thermocouples,
     cut it tenfold in the wooden case.
   - *Identifiability.* A warm mass that follows the swap produces exactly the
     time pattern of gravity and leaves clean residuals, and ABBA cannot
     separate two responses to the same regressor. The issued kit therefore
     includes controls that change heat without changing the gravitational
     geometry: heater jackets (warm one mass by 1 K at fixed positions and
     record the torque per kelvin), swaps with equilibrated versus freshly
     handled masses at the same positions, and remote-pulley versus hand moves
     (the observer's 100 W and 70 kg in the room). The mass–case thermocouples
     record the regressor. The suite checks that each contrast is visible at
     ≥ 3σ within the calendar and the starting allowance on acceptance seeds.
   - *Second enemy, stated so it is not hidden.* With φ ≈ 2×10⁻⁴, using the
     period κ for a 40 min deflection is off by about 0.05 %, below par.
   - Geometry corrections: the rod, the far masses, and the measured distance
     r, whose relative error doubles in G. The δ allowance at r = 0.225 m is
     0.007 % (§4.5).
4. **SMALL BALANCE.** Deliverable: G at one tenth of the linear scale
   (s = 0.1), in a cupboard, plus the apparatus observable κ_g of the client's
   near configuration (independent method, §8.1). Enemies: warm masses and
   geometry metrology.
   - *Boys' scaling.* For similar geometry at fixed density, I, the
     gravitational torque and the required stiffness all scale as s⁵, so at a
     fixed period the deflection does not depend on scale. With ℓ ∝ s,
     κ ∝ d⁴/ℓ needs d ∝ s^{3/2}, and the tensile stress stays constant. At
     s = 0.1 the 0.37 mm tungsten becomes 12 µm, below the shop's thinnest
     tungsten. The player can choose quartz (drawn to order, 3–20 µm, lower
     loss) or a shorter, thicker fibre and a shorter period. The catalogue,
     not a rule, makes quartz attractive.
   - *Convection.* Shrinking switches off the *unsteady* part, the noise,
     because Ra_w ∝ P²|ΔT_h|w³ at a fixed face difference (∝ P²w⁴ at a fixed
     gradient). The steady, swap-correlated torque from a mass that keeps its
     temperature excess scales as ΔT w² a r ∝ s⁴, against gravity's s⁵, so its
     relative size grows as 1/s. Warm masses bite harder in the small balance.
   - *Metrology.* The caliper's fixed tolerance makes δr/r grow as 1/s: at
     r = 22 mm a ±0.02 mm tolerance is 0.05 % in r and 0.1 % in G.
   - *Brownian floor.* At a fixed frequency and loss angle, the thermal
     torque's amplitude spectral density scales as √κ ∝ s^{5/2}, and the signal
     as s⁵. The observable that sets the floor is the standard error of the
     per-cycle demodulated deflection. With φ = 2×10⁻⁴ and 80 min cycles, one
     day of cycles gives a relative error of 1×10⁻⁸ at s = 1, 3×10⁻⁶ at s = 0.1
     and 2×10⁻⁵ at s = 0.05. It reaches 0.1 % per day only near s ≈ 0.01. Gas
     damping and readout change these numbers, and the suite measures them.
     Shrinking stops at metrology and warm masses long before the Brownian
     floor.
5. ★ **TIME OF SWING.** Deliverable: G from the period shift between the near
   and far positions, plus the apparatus observable ΔT₀, the period shift
   itself. Enemy: anelasticity.
   - The Kuroda bias is b_K ≈ (dκ'/d ln ω)/(2Iω²) ≈ φ/π for the specified
     chain (0.986 φ/π at T₀ = 330 s). With annealed tungsten that is 64 ppm,
     and with tungsten as drawn 320 ppm, which is invisible at a 0.5 % par. The
     contract therefore issues hard-drawn copper (φ = 5×10⁻³–10⁻²,
     b_K = 0.16–0.32 %) and aims at a par near 0.05 %, so that the bias is
     several σ.
   - **Gate.** Before the contract is written, a headless spike must show
     that the intended bot resolves b_K at ≥ 3σ in ≥ 80 % of a fresh acceptance set
     within the calendar. Otherwise the contract is cut.
   - Measure φ by ringdown in vacuum, choose the fibre, the temperature
     coefficient of κ, and compare with papers 3 and 4.

**Chapter 3 · Fields and light** (basement)

6. **BISMUTH.** Deliverable: χ with its sign, for two samples (value; the
   mean of the two D). The name is the client's: the supplier sold both
   samples as bismuth. The Committee's prior allows either sign (− with
   p = 0.7) because labels and samples are unreliable, and finding out is part
   of the job. Enemy: ferromagnetic contamination and stray fields.
   - Below saturation, intrinsic χ and soft dust cannot be separated by
     reversal, sweeps or rotation (§4.7). Separate them above the dust's
     saturation with the 1 T magnet, or with a clean-and-remeasure series.
   - Null the background with the Helmholtz pair before reversing: its cross
     term is odd in current. Rotate by 180° to tell remanent dust from the
     cross term.
7. **LIGHT PRESSURE.** Deliverable: c (value). Enemy: the radiometric force.
   - A rough vacuum is worse than air near the vane's P*.
   - Separate the photon and gas impulses by extrapolating to P → 0 in the
     molecular regime, by the silvered/black vane pair, and by time-resolved
     fits (§4.8). Short exposures alone do not remove the gas impulse.
   - Measure the power at the vane with the bolometer in the vane's own
     holder, behind the same window and aperture stop, alternating with vane
     runs. Electrical substitution calibrates absorbed watts; the bolometer's
     absorptance (datasheet), the vane's reflectance (measured on the reflected
     beam, in which the absorptance cancels) and the substitution and
     reflected-path terms complete the budget (§4.8).
8. ★ **RATIO OF UNITS** (deferred, §12). Deliverable: c via ε₀, using a
   capacitor discharged through a ballistic galvanometer, plus the apparatus
   observable: the capacitance of the client's capacitor. Electrical standards
   come from the standard cell and resistor (§2.1). Enemies: leakage,
   dielectric absorption (the capacitor's own creep), and galvanometer
   damping. It is an independent check on paper 7.

**Chapter 4 · Nulls**

9. **EQUIVALENCE.** Deliverable: η(Al–Pt) and η(Cu–Pb), each in the null form
   (§8.1), scored as the mean. Enemies: gravity gradients from the building
   and the observer, and the diurnal temperature cycle at the solar signal's
   period.
   - *Signal and floor.* For the issued pendulum (10 g bodies, L/2 = 2 cm,
     tungsten as drawn 20 µm × 1 m, κ = 2.5×10⁻⁹ N m rad⁻¹, φ ≈ 10⁻³),
     η = 10⁻¹¹ gives 3.4×10⁻¹⁷ N m at a_⊥ = 1.7×10⁻² m s⁻². The thermal torque
     noise at a one-day modulation is 2.4×10⁻¹⁴ N m Hz^{−1/2}, or 1.5×10⁻¹⁷ N m
     over 30 days. The backgrounds set the real floor: the building gradient
     couples through the beam's imperfect multipoles at 1φ, and the
     temperature cycle sits at the Sun's period. The suite must show the
     signal and the background envelope at the smallest violation that the
     card calls detectable. Universes below it end as bounds, which the null
     form scores properly.
   - Step the turntable by 45° (eight positions) to see both quadratures of
     1φ and 2φ. Use compensating masses for q₂₁ and stay out of the room.
     Separate the thermal signal at the Sun's period by an independent
     thermometer regression and by turntable modulation, which moves the
     signal to the rotation frequency and leaves the temperature where it is.
   - A nonzero ε predicts the ratio between the pairs,
     (q_Cu − q_Pb)/(q_Al − q_Pt), which a physicist can test.
10. **INVERSE SQUARE.** Deliverable: δ in the null form, from a shell or
    cylinder null geometry. Enemies: shell non-uniformity, patch potentials and
    Newtonian end effects. Rotate the shell by 180°, add a Faraday screen, use
    a longer cylinder, and subtract the Newton calculator's end effects for
    the entered geometry (§4.5).

**Chapter 5 · Grains** (vault)

11. **FLOOR.** Deliverable: the amplitude of the client's sealed periodic
    torque standard, which is near the thermal floor. Enemy: Brownian torque
    noise. Raise Q (vacuum, fibre choice), cool, integrate longer, and choose
    the modulation frequency. Avoid the microseism near f₀.
12. **BROWNIAN** (after its feasibility spike, §12). Deliverable: k_B (value)
    from ⟨θ²⟩ = k_BT/κ₀. Enemies: the readout floor, excess noise, correlated
    samples, and κ from the period not being κ₀.
    - *Bench.* A glass mirror 2 × 3 × 0.15 mm, hung with its 2 mm edge
      horizontal across the axis (m = 2.25 mg, I = 7.54×10⁻¹³ kg m², plus a
      quartz mount bead of 2–8 % of I with its own calibration), on quartz
      5 µm × 0.2 m (κ = 9.5×10⁻¹² N m rad⁻¹, ±20 % until measured; load stress
      1.1 MPa). T₀ ≈ 1.8 s. At 293 K in the open universe θ_rms ≈ 21 µrad,
      41 µm of spot at D = 1 m. It hangs in a small sealed cell in the vault.
    - *Equilibrium protocol.* The relation holds when gas and fibre share one
      temperature, the clamp is fixed, the zero is constant, nothing drives
      the mirror and κ₀ + κ_g > 0 (§4.1). After hanging, pumping or a
      temperature change, the player waits out the transients, which the
      logbook shows.
    - *Observable.* Block-average the **squared** centred angle; averaging the
      angle itself looks spectacularly precise because half-cycles cancel.
      Subtract the readout variance measured on the fixed reference mirror,
      and correct the exposure filter (2.5×10⁻⁴ at 1/64 s). Steady torques move
      the mean and vanish on centring. Slow drift needs a high-pass whose
      window W ≫ τ_c costs a bias of order τ_c/W, which the suite tests.
    - *Time budget.* The relative variance of the variance estimate is
      4∫ρ_θ² dt / L. At T₀ = 1.8 s an ideal 1 % takes 3.2 h at Q = 1, 6.8 h at
      Q = 4, 13 h at Q = 8, and 663 days at Q = 10⁴. Gas damping sets Q. At
      atmosphere the mirror's continuum drag gives Q ≈ 4. Q stays near 4–6
      down to about 100 Pa, rises through the transition regime, and reaches
      the quartz's ~10⁴ in high vacuum. The working pressure is therefore
      atmosphere or ~1 kPa, not vacuum. 100 Pa lies within a decade of the
      mirror's radiometric peak in some universes (below), which a player can
      discover with a pressure series. Par is about 1 % in a 10-day calendar,
      with about 1.5 game-days of recording once readout and excess are
      included; the spike confirms or revises this.
    - *Pressure invariance* (Kappler). The radiometric length of the mirror is
      its 2 mm face width, and the sealed cell's printed clearance is at least
      3 mm, so P* lies between 3.4 and 34 Pa (§4.4). At 100 Pa the radiometric
      response is then between 7 % and 61 % of its peak, depending on the
      seeded Kn_pk, so 100 Pa is not a clean pressure. At 1 kPa it is at most
      7 % of peak (at most 0.5 % of the peak *excess variance*), and at
      atmosphere under 0.1 %. Lamp-supply fluctuations drive the radiometric
      torque within the mirror's bandwidth. Design target: at least 10 % excess
      variance at P*, at most 0.3 % at atmosphere and at 1 kPa, set by the
      lamp-noise and face-coupling coefficients. When the motion is thermal,
      the variance agrees between atmosphere and 1 kPa. The spectrum changes
      visibly only in the transition regime below about 100 Pa, where the
      excess also appears; the game's Kappler lesson is that the trace's
      character changes with pressure while its variance does not until the
      lamp's radiometric drive sets in. In the sealed millimetre cell Ra ≪ 1,
      so the flow is steady and only moves the mean.
    - *κ₀.* One free period gives κ'(ω₀)/I. I comes from the added-inertia
      method with a calibrated rider (two periods, known ΔI), or from the
      micrometer and balance plus the mount bead's calibration. The fully
      relaxed dynamic correction κ'(ω₀) − κ₀ is about 11 φ κ₀ for the specified
      chain. Within a finite record the slowest elements never relax, so the
      effective stiffness lies between κ₀ and κ'(ω₀). The player bounds φ by a
      vacuum ringdown (τ = 2Q/ω₀ ≈ 1.6 h at Q = 10⁴); quartz with φ ≲ 10⁻⁴
      keeps the correction ≲ 0.1 %. Silk and tungsten make it a trap.
    - Calibrate the thermometer at the ice point and a second standard.
13. **CHARGE** (deferred, §12). Deliverable: e, plus the apparatus observable
    A, the slip constant of the issued oil (§4.9). k_B·F/R predicts e without a
    drop, but not A. Enemies: the slip correction, evaporation, chamber
    convection, timing scatter and charge jumps. Measure many drops, find the
    quantum from observed unit jumps, run a pressure series for A, and choose
    the oil.

**Chapter 6 · Review**

14. **RETRACTION.** Deliverable: the mechanism behind a rival lab's retracted
    paper (category form) and a corrected value (value form). The materials
    are the rival's charts, their logbook, and their apparatus, which is sealed
    but can be run. The enemy can be any of the six in §5. The player diagnoses
    it with the same countermeasures, on a box they cannot open.

Constants are measured more than once on purpose: G in 3, 4 and 5; c in 7 and
8; and k_B and e linked through 12 and 13. The calibration tests aggregate a
repeated constant per career (§11.3).

### 9.3 Memos

Each contract has two or three memos from the laboratory's senior assistant.
They are closed by default and get stronger in order. The first restates what
the record shows ("the zero wandered by more than the deflection, and faster
when the radiator was on"). The last names the idea in one sentence. No memo
gives numbers that depend on hidden values. Opening a memo is noted on the
career wall without penalty.

## 10. Code layout

```
index.html
src/sim/rng.js          counter-based normals (Philox-4x32-10) keyed by (source, lab step); H() key derivation
src/sim/linalg.js       small dense matrices, expm (Padé 13, scaling & squaring), Bartels–Stewart, symmetric eigensolver
src/sim/lti.js          exact discretisation (Lyapunov Q per bath, substep composition), exact-key cache
src/sim/labstate.js     absolute clock, continuous state, event log, checkpoints
src/sim/room.js         exogenous processes per room
src/sim/thermal.js      lumped network, gas conductance, re-linearised radiation
src/sim/gas.js          pump and valve, outgassing ages, damping, convection drag, radiometric
src/sim/gravity.js      pair laws with δ, sphere/shell/cylinder tables, rods, gradients, Newton calculator core
src/sim/fibre.js        κ, Maxwell chain, bounded creep, tempco, breakage
src/sim/magnet.js  optics.js  seismic.js  drops.js  galvanometer.js
src/sim/torsion.js      core SDE assembly from a bench description, stops
src/sim/run.js          schedule → events → chunked integration → sampled channels
src/sim/worker.js       Web Worker entry; the only holder of a world
src/sealed/README.md    "do not open; see DESIGN §2.5"
src/sealed/universe.js  constants and instance from seed
src/sealed/committee.js judge(), reveal(), ledger
src/lab/parts.js        catalogue, datasheets, costs
src/lab/instruments.js  metrology
src/lab/economy.js      the §8.5 state machine
src/lab/store.js        localStorage event log, IndexedDB samples, export
src/lab/api.js          LabAPI: shop, bench, schedule, run, analysis, worksheet, publish (UI and bots)
src/analysis/*.js       fit (LM), lockin, welch, block, regress, histogram, worksheet (units, propagation)
src/contracts/NN-*.js   contract definitions + bots; index.js
src/ui/*.js             screens; strip chart on uPlot
vendor/uplot/           vendored
test/*.test.js          node --test
scripts/ui-check.mjs    playwright smoke, layout and economy-state checks
docs/scoring.md         propriety derivations
```

Plain ES modules. `sim/`, `sealed/`, `lab/` (except `store.js`) and
`analysis/` have no DOM dependency and run under node. The FFT is vendored
(fft.js); everything else is small enough to write.

## 11. Verification

### 11.1 Physics unit tests (open seeds)

Every statistical test states its estimator, its effective sample count and a
confidence interval, and its tolerance comes from that interval, not from a
fixed percentage.

- **Equilibrium.** From the joint stationary distribution: ⟨θ²⟩ =
  k_BT/(κ₀ + κ_g) and ⟨θ̇²⟩ = k_BT/I within their 99 % intervals, at several Δ.
  The discrete identity Σ = ΦΣΦᵀ + Σ_j Q_j against the analytic equilibrium
  covariance, to 10⁻¹⁰ relative (Frobenius, nondimensional). With
  T_gas ≠ T_f, the covariance matches the Lyapunov solution.
- **PSD.** The Welch PSD of thermal-only runs against the aliased,
  exposure-filtered reference (§4.11), one-sided per Hz, by octave band, with a
  χ² test whose degrees of freedom come from the segment count. Structural
  low-frequency power is included.
- **Exact steps.** Deterministic step and impulse responses match the analytic
  ones to 10⁻⁹ of the peak response. Stress corners: fast damping with a large
  Δ (no overflow), and weakly driven slow modes (Q_j semidefinite to
  round-off).
- **Hold and cache.** Halving the forcing grid changes the fitted period,
  lock-in amplitude and variance by less than a tenth of par u. Cached and
  uncached-fine estimates agree within the same margin across a pump-down and
  source swaps.
- **Anelasticity.** Against the chain's own κ'(ω) and loss tangent (§4.2),
  not the ideal φ. A vacuum ringdown recovers the chain's loss tangent within
  its own interval. The time-of-swing bias matches the chain's prediction.
  Creep saturates at τ_sat and resets on re-hanging.
- **Gravity.** Sphere = point at δ = 0 to 10⁻¹². F(r₀)r₀²/(mM) = G. Shell
  theorem; on-axis cylinder centre; displaced point in a finite cylinder
  against quadrature. The O(δ) remainder against δ ≠ 0 quadrature at actual
  aspect ratios. The CoM-offset model against quadrature of a sphere with a
  linear density gradient. A symmetric configuration gives zero torque. κ_g
  has the sign of the time-of-swing method. Linearisation against nonlinear
  RK4 stays below 10⁻⁴ of the signal. The composition force is projected
  perpendicular to the plumb line and never couples to the centrifugal term.
  Eight turntable positions recover both quadratures.
- **Gas and convection.** Pump-down with surface ages, valve and motor states.
  γ_gas limits, including the r² arm dependence. The radiometric peak at each
  issued part's P*. Steady convection ∝ P. Onset of unsteadiness scaling as
  P²w⁴ under an imposed gradient and as P²w³ under an imposed face difference,
  tested separately. The WEIGH THE EARTH torque table (§9.2) reproduced.
  Both heater orientations (jacket on the left mass, then the right) and both
  signs of an imposed gradient: the steady torque reverses with equal
  magnitude, Re and the correlation time are unchanged, and ΔT_h = 0 gives
  zero torque. The radiometric scan from 1 Pa to atmosphere for the issued
  mirror and vane at Kn_pk = 0.1 and 1 puts each peak inside its printed range.
  Stops and off-scale behave as §4.1.
- **Light.** The pulse identity ∫ΔT dt = (1 − R)t_wE/G_v. Each of the three
  separation observables recovers F_ph within its interval. Symmetric
  illumination cancels both forces. The bolometer chain (cooling curve,
  electrical substitution, common-geometry swap, reflected-beam R) recovers the
  power at the vane face within its budget, and omitting the absorptance term
  biases it by the hidden α_b.
- **Thermal.** The analytic steady state and time constants of a one-shell
  network. The gas-conductance limits.
- **Magnetism.** Below saturation, χ and soft dust are not separable (rank
  one); with saturation or etching they are. The background cross term is odd
  in I and does not flip with rotation. An isotropic induced beam moment gives
  zero m × B torque.
- **Drops** (when built). Stokes and Cunningham limits; MSD = 2DΔt; crossing
  times against step refinement; recovered e against step refinement.
- **RNG and replay.** Identical traces under chunking, stop and resume, an
  added sensor and an unrelated toggle. A run with an unrecorded wait and a
  run that records through the same wait give bit-identical states at the end
  of the wait and bit-identical samples afterwards, on the same engine.
  Adding a photo-recorder channel inside cells already observed by the eye
  leaves the eye's readings unchanged. The sub-grid bridge reproduces the
  grid path's conditional mean and covariance (checked against a run on a
  grid 2¹⁰ times finer) and delivers the eye's 1/2 s and the recorder's 1/64 s
  exposures exactly. Every component of a rank-r bath factor has its own key,
  and identical per-bath normals survive a damper change while the physical
  response changes. A stored run replays its readings exactly. A different
  engine version refuses to resimulate.

### 11.2 Seal tests

- The import graph shows only `sim/worker.js` and the committee reaching
  `sealed/`.
- `judge()` returns exactly `{standing, claimed}`.
- `reveal()` refuses an unlocked career.
- The erratum limit is enforced, and errata never change a paper's D.
- The ledger's hash chain records every import and `judge()` call.
- The commitment covers the seed, engine version and contract set.
- There is no `console.*` in `sealed/`.
- Fixtures contain only open seeds.

### 11.3 Contract suite

Each contract's bots run through `LabAPI` under the real cash and calendar
rules.

- **Seeds.** Three disjoint sets of open universes, plus a prior-edge set.
  *Dev* (40) is for fast regressions, tuning and par. *Validation* (400) runs
  nightly as a regression check; because its results inform development, it
  counts as tuning data and never certifies a contract. *Acceptance* sets
  (400 each) are drawn fresh when a contract version is frozen, from a key
  committed in the repository before that version's tuning began, and are run
  exactly once against the frozen version. Every pass criterion below is
  judged on the acceptance set. A failure retires that set into validation,
  returns the contract to tuning, and the next freeze draws a new acceptance
  set. The *prior-edge* set sits at the edges of every prior.
- **intended** (acceptance). Mean z within ±0.15; std(z) within its 99 %
  interval of 1; coverage of |z| < 1 and |z| < 2 within the binomial 99 %
  intervals of 0.683 and 0.954; the 95 % upper bound on the notice rate below
  2 %. Bound hit rates are tested separately in zero and nonzero universes,
  class forecasts by reliability, and tails by apparatus regime (for example
  wooden versus copper case). A constant measured in several contracts is
  aggregated per career with cluster-robust errors. A bot with z ~ N(1, 1)
  fails the first test.
- **naive.** Draws notices in at least half the universes, or lands more than
  1 decimal below par, and its first record shows the enemy's signature. The
  obvious approach must fail in a way the record shows.
- **algebra.** Uses only tools, calculators and the worksheet, with no
  derivation beyond algebra. It must reach par − 0.3 decimals on the
  acceptance set. This keeps the game honest for the friend.
- **expert.** No fixed margin on every contract. Each contract reports an
  information bound (the Cramér–Rao bound from the simulator's own noise model
  within the calendar, computed in open universes) and par's distance from it.
  At least one slice contract must show an expert strategy improving decimals
  against lab days and grant by a measured margin. Contracts where par already
  sits near the bound are noted, not forced.
- **exploits.** Prior-only, a no-data null guess (X = 0, p₀ = 1), a recycled
  earlier paper, the Bureau reference used as the deliverable, a deliberate
  first retraction followed by an erratum, early lock and skipping. Each must
  score below the intended bot in expectation, with its interval. Two more
  test the conditional incentives:
  - *selectiveSkip* runs the intended measurement, then publishes only when
    its posterior is favourable (for a null, when the posterior null
    probability has not fallen) and skips otherwise. It must not beat the
    intended bot that always publishes, and in every data stratum the
    intended bot's mean D must be ≥ 0 within its interval.
  - *retractionNearFloor* publishes a deliberately bad paper while its cash
    sits at the allowance floor, then pursues the erratum, and is compared
    with the same career publishing honestly. Its cash, inventory and later
    decimals must be no higher, at the floor and with a large balance, and its
    erratum must have the full ⌈calendarDays/2⌉ window when published on the
    last day (§8.5).
- **ablation.** With the contract's `ablate` mechanisms switched off (a
  test-only switch), the naive bot stands in at least 90 % of universes. This
  shows that the simulator's named enemy causes the naive failure. It says
  nothing about whether a player can discover the cause.
- **discrimination** (fairness, §2.2). Each `discriminate` pair is two
  culprits that produce similar first records (warm masses versus a
  miscalibrated r; convective drift versus anelastic relaxation). The
  diagnosis bot works in two stages. First, seeing only the first record and
  the shop, it commits to one affordable intervention; it has no access to
  which culprit was injected. Second, the intervention is run, and the bot
  inspects the resulting record and names the culprit. It must name the
  culprit correctly in ≥ 90 % of acceptance cases, within the calendar and the
  starting allowance. The pairs are chosen so that the first records are
  similar, which is why the culprit can only be named after the intervention
  has been seen.
- **prior coverage.** The intended bot passes on the prior-edge set.
- The per-career calibration display is an illustration (§8.4), not a test.

### 11.4 Performance and UI

- The browser benchmarks of §4.11, warm and cold, including allocations,
  storage, rendering and cancellation.
- The strip chart stays above 30 fps with 10⁶ points (uPlot decimation).
- Playwright: build a bench, run, fit, publish in the teaching bench; every
  §8.5 state reached from the UI with an empty inventory; layout at 1280×800
  and 1920×1080.

### 11.5 Playtests

Only a human can judge whether a discovery feels earned. Every slice is played
blind (§12).

## 12. Vertical slice: one blind experiment

**Slice 0 is WEIGH THE EARTH, played blind, before anything else.** The
question it answers: can a player see a credible but wrong result, predict
what a change to the apparatus will do, and use a second record to decide
whether they were right? Everything not needed for that waits.

- **Engine.** rng (counter-based), linalg and lti (exact steps, Lyapunov Q),
  lab state with event log and checkpoints, fibre (chain, bounded creep,
  tempco), torsion core with stops, thermal network (wooden case, optional
  copper inner case and foil, source masses with heater jackets, observer,
  local and far air, ground floor), the convection drag law, gravity (spheres,
  rods, the δ path, the observer as a mass), seismic (ground twist and
  imbalance; no pump), optics (lever, eye and telescope, lamp), clock with time
  signal, and the metrology needed for r and temperatures. Not in slice 0: gas
  pumps, vacuum, radiometric force, magnetism, light, shells, turntable,
  drops, galvanometer, the vault, the rival generator.
- **Issued and shop.** The bench of §9.2 item 3, the wooden case, heater
  jackets, mass–case and case thermocouples, hand and remote-pulley moves.
  Shop: copper inner case, foil shield, telescope, cathetometer.
- **UI.** Contract card; bench; schedule with repeat blocks, next-event skip
  and stop-and-keep; strip chart with cursors; synchronous average with
  per-cycle values and per-cycle difference; overlay of two records; a short
  editable uncertainty budget (named terms, a quadrature sum, no formula
  typing required); publish and reveal. A unit-labelled relation for G with a
  worked example on unrelated teaching data, plus the optional memos. No PSD,
  no block averaging, no Monte Carlo worksheet, no career wall beyond this
  contract.
- **Teaching bench.** A calibrated reference run in an open universe, with
  the truth shown. SPRING may appear there as an unscored ten-minute
  calibration exercise (period, caliper, gauge blocks).
- **Bots.** intended, naive, algebra, the exploit bots, and the diagnosis bot
  for warm masses versus a miscalibrated r. No expert requirement.
- **Starting numbers, to be tuned.** Signal ±2.83×10⁻⁷ N m, deflection
  ±0.94 mrad (1.9 mm of spot at D = 1 m). Par about 0.5 %, which is
  1.78 + (z_P² − z²)/(2 ln 10) decimals under §8.2, about 1.6 in expectation
  for the open universe's G. Calendar 20 days.
- **Protocol.** The user plays first, then a physicist and a friend who knows
  algebra. Before the player's first intervention run, the game asks for a
  one-line prediction of its effect, and afterwards asks what changed. Both
  answers are logged. Record the time to the first meaningful comparison (two
  records overlaid or differenced), memo use, the number of runs, whether the
  first paper was biased, whether and how the player recovered, and z at the
  reveal.
- **Pass.** Every player makes a prediction that a run then tests, and at
  least two of the three find the warm-mass bias from the controls without the
  last memo. Otherwise rework the bench or the UI before building more.

In parallel with slice 0, a headless **BROWNIAN feasibility spike** runs on
open seeds: the 1 % budget at atmosphere and at 1 kPa within the calendar,
including readout and excess noise; a pressure scan from 1 Pa to atmosphere at
both ends of the Kn_pk range, giving Q(P) and the excess variance(P), with
the peak inside 3.4–34 Pa and the excess targets of §9.2 item 12; pressure
invariance between atmosphere and 1 kPa; the window bias; and the 1/32 s-grid
performance target. BROWNIAN becomes a
contract only if the spike passes.

After slice 0 passes: **slice 1** adds SPRING and LOADED BEAM as full
contracts, the career wall, the §8.5 economy and a three-contract slice career
with lock and reveal. It is played blind too.

## 13. Build order

1. Sim core (rng, linalg, lti, labstate, fibre, torsion) with the §11.1
   tests. Then thermal, convection, gravity, seismic and optics for slice 0.
2. In parallel: the sealed universe and committee with §11.2 tests; LabAPI
   and the slice-0 analysis tools; the UI shell.
3. WEIGH THE EARTH with its bots and suite. Tune on dev seeds, watching
   validation; freeze; run the fresh acceptance set once (§11.3). Start the
   BROWNIAN spike.
4. The slice-0 playtests. Revise this document with what they show.
5. Slice 1 (SPRING, LOADED BEAM, career, economy), played blind.
6. SMALL BALANCE, then the TIME OF SWING gate; chapter 3 (magnetism,
   light); chapter 4 (nulls); FLOOR and BROWNIAN if the spike passed; chapter 6
   (rival generator). Drops and the galvanometer come last, and only if the
   torsion contracts have proved fun. Each contract arrives with its bots,
   ablations and discrimination pairs.

## 14. Open risks

- **Phenomenological laws.** A physicist who probes convection or
  radiometric scaling closely may find the interpolations. The limits and
  amplitudes are argued in §4.4 and §9.2, but the shapes in between are fitted
  forms. Mitigation: publish the model classes (§4) and keep the coefficients
  order one and per part.
- **Calibrating difficulty with bots.** Bots can be over-tuned to the
  simulator in ways humans are not. Held-out seeds stop over-fitting par; only
  playtests settle difficulty and discoverability.
- **Pacing.** Real runs take game-days. The game must feel like planning
  followed by reading a record, not waiting. Next-event skip, repeat blocks
  and stop-and-keep carry this.
- **Scope.** Fourteen contracts across six kinds of apparatus. Torsion with
  room, gas and thermal covers eleven of them. Drops, the galvanometer and the
  shell geometry are separate work and are deferred until the torsion
  contracts are proved.
- **Universe luck.** Attainable D on a null contract differs between a zero
  and a nonzero universe, and the relative score widens the spread: a
  measured bound can earn up to 5.9 decimals on δ and 11.0 on η in a universe
  near the top of the prior, against at most 3.2 and 3.9 in a null universe. The reveal
  shows the intended bot's D in the same universe (§8.4) so the player can see
  it. If playtests show one lucky paper swamping ΣD, scale D_bound by a fixed
  positive factor per contract; that keeps it proper.
- **The fine's incentive.** Its worth in decimals is not predicted, only
  measured by career bots. If it pushes u up by more than a few percent, lower
  it.
- **Teaching-bench learning.** Practice could teach the distributions of
  seeded room parameters, which are only priors. Watch for it in playtests.
- **Anelastic model.** Two elements per decade give about ±2–4 % ripple in
  the loss tangent, and the tests compare against the chain itself. A
  physicist may still question fine spectral structure.
- **Determinism.** `Math.exp` and `Math.sin` are not bit-identical across
  engines, and near a threshold a tiny difference can change a cache bin, an
  event or a standing. So no cross-engine bound is claimed. Stored samples
  are the record, saves pin the engine version, and replay never
  resimulates on a different engine.
- **The seal.** It is discipline, not cryptography (§2.5). A blind developer
  career depends on agents following the developer-blind rule.

## 15. Revisions after review (2026-12-05)

The Codex review (`docs/codex-critique.md`) raised ten material objections.
The sections above have been rewritten; this list records what changed and
why.

**15.1 Scoring exploit (objection 1; §8, `docs/scoring.md`).** Publishing
0 ± (tiny) on a null contract earned unbounded expected score, because the log
score diverges on the prior's atom at zero and an erratum replaced the bad
score with a finite one. The old bound score diverged too once the posterior
null probability exceeded 0.95. Now each contract has one preassigned form.
Null contracts (δ, η) use class probabilities with a bounded Brier score plus
a 95 % bound scored by a quantile score with g(v) = log₁₀(v + X_c), which is
strictly proper and finite at zero. No score is ever replaced: an erratum is a
separate recovery record. Every form is normalised so that a prior-only report
is worth 0, and skipping cannot help a calibrated player. The per-decimal cash
bonus is gone; each contract pays a fixed fee. Two-sample and
independent-method contracts have a defined single contribution. Bounds and
classes have their own notice rules and reveal diagnostics. The scoring notes'
sign error is fixed, and the retraction incentive is solved exactly
(s* = 1.061 at C = 3, not the extrapolated 1.09).

**15.2 Convection amplitude and identifiability (objection 2; §4.3–4.4,
§9.2 items 3–4).** The old law, k_c ρ g β s⁴ ΔT_h, gave about 4×10⁻³ N m at
0.1 K, four orders of magnitude above the 2.8×10⁻⁷ N m signal. It is replaced
by drag on the suspended parts from a conduction-regime slot flow, with a
signed budget: 30 % of the signal at 0.1 K, 1.4 % at 10 mK, 0.13 % at 1 mK.
Rayleigh scaling is stated separately for a fixed face difference (P²s³) and
a fixed gradient (P²s⁴); onset of unsteadiness is a per-enclosure fit. Stops
and off-scale states are modelled. The main bias now comes from source masses
that lag the room, and the issued kit includes controls that change heat
without changing gravity (heater jackets, equilibrated versus handled masses,
remote versus hand), with a suite test that they are visible within the
starting grant. Boys' scaling is corrected (d ∝ s^{3/2}, constant stress,
quartz chosen through the catalogue), the warm-mass bias grows as 1/s, and the
Brownian floor in SMALL BALANCE is quantified: metrology stops shrinking long
before it.

**15.3 BROWNIAN protocol and time budget (objection 3; §4.1, §9.2 item 12,
§12).** Equilibrium conditions are stated and reference runs start from the
joint stationary distribution. The observable is the squared centred angle,
corrected for readout and exposure. At Q = 10⁴, 1 % takes 663 game-days, so
the working point is gas-damped (Q ≈ 4 at atmosphere: 6.8 h ideal). Pressure
invariance uses atmosphere and 100 Pa; excess near P* is a stated target. κ₀
comes from a rider and a bounded dynamic correction via a vacuum ringdown. The
PSD convention is one-sided per Hz. BROWNIAN leaves the first slice and gets a
feasibility spike.

**15.4 Kuroda (objection 4; §4.2, §9.2 item 5).** The chain is now fully
specified (two elements per decade, τ_min below 0.05/ω₀, end weights halved),
and tests compare against its exact predictions (0.978 φ and 0.965 φ at the two
periods, against 0.856 φ and 0.377 φ before). The Kuroda bias is derived from
the dispersion, and the static-deflection error is stated separately. Because
320 ppm cannot be seen at a 0.5 % par, TIME OF SWING issues a lossy copper
fibre, aims at about 0.05 %, and is gated by a feasibility spike. Log-creep is
tensile only, saturates, and resets on re-hanging.

**15.5 Pressure and thermal models (objection 5; §4.3–4.4, §4.8).** Each
part's radiometric length, peak Knudsen number (0.1–1), face difference, force
direction and arm are specified, and the "near 1 Pa" promise is replaced by
ranges per part plus a scan test. LIGHT PRESSURE no longer relies on short
exposures (the delayed gas impulse survives them); it uses molecular-regime
extrapolation, a silvered/black vane pair and time-resolved fits, and drops
symmetric illumination. The bolometer includes losses and electrical
substitution. Outgassing uses surface age, not 1/t. Valve and motor states are
separated. Gas conductance depends on pressure; mirrors and vanes have two face
nodes; local air responds to the observer; radiation is re-linearised with a
declared temperature range. Gas damping carries the r² arm dependence.

**15.6 Numerical exactness and cost (objection 6; §4.11).** Forcing filters
within the core's bandwidth are part of the exact linear state, and slow
drivers' hold error is tested against par. Process noise is computed per bath
from Lyapunov solutions, with substep composition, scaling and semidefinite
checks, instead of a Van Loan block that can overflow. Stiffness and inertia
are never quantised, and the cache is tested on estimated quantities. Sampled
spectra are compared with an aliased, exposure-filtered reference. Performance
targets are per browser, warm and cold, and storage is bounded.

**15.7 Lab time, replay and acquisition (objection 7; §2.4–2.5, §4.10–4.11).**
The lab has one absolute clock and continuous state; recordings are windows.
Saves are event logs with checkpoints and stored samples, pinned to engine
versions. Noise is counter-based per source and per lab-grid step, so stop,
resume and added sensors do not change traces, and each bath keeps common
random numbers under hardware changes. Read noise is tied to exposure and
photon count, with a maximum rate per device. One clock model serves
schedules, timestamps and the time signal. The one-bit leak is limited to a
forward-only history, and the ledger discloses branches.

**15.8 Later contracts (objection 8; §2.1, §4.5, §4.7, §4.9, §9.2).** G is the
force constant at r₀ = 0.2 m, with a printed δ allowance. Shell and cylinder
cases are tested separately, and the CoM-offset model is declared. The
equivalence torque uses the gravitational acceleration perpendicular to the
plumb line, has a dimensionless charge, uses eight turntable positions, and
has its signal and thermal floor quantified. BISMUTH gains saturation and
cleaning levers, background cross terms and a correct beam torque, and its name
is explained. Units are a stated fiction with a material metre, so c is
measurable. Independent-method contracts score an apparatus observable. The
drop model uses a position SDE with buoyancy, slip range, evaporation,
first-passage timing and unit jumps. Drops and the galvanometer are deferred.

**15.9 Blind playtest first (objection 9; §8.5, §12–13).** The first slice is
one blind WEIGH THE EARTH experiment with a small UI, controls, a prediction
prompt and measured outcomes (time to first comparison, memo use, recovery).
BROWNIAN gets an independent spike. The economy is an explicit state machine
with deadlines, stipend floor, resale, a second retraction, abandonment and
unlock paths, each tested from the UI.

**15.10 A suite that can fail a biased game (objection 10; §11.3).** Held-out
seeds, mean signed error, interval coverage with binomial intervals, bounds by
zero and nonzero universe, tails by regime and career-level clustering replace
the 2-in-40 rule, which a z ~ N(1, 1) bot passed. Exploit bots run under the
real economy. The fixed +0.5-decimal expert gate becomes an information-bound
comparison. Ablation is relabelled as a simulator check, and discrimination
pairs test that an affordable intervention separates culprits with similar
first records.

**15.11 Minor points.** Hardware numbers checked (SPRING T₀ = 328 s; Brownian
mirror orientation and mount; fibre load ratings; the issued Cavendish fibre is
annealed tungsten, now in the catalogue). SPRING's budget states which term is
read-noise dominated. Datasheets give ranges and say whether a figure is a
tolerance, a standard uncertainty or a 95 % interval; two-point calibrations;
joint covariances; effective tempco includes expansion. Added-inertia and ABBA
limits stated. Isolation uses base transmissibility. The optical reference
stands on the pier; unavailable readings have a status; the reveal keeps
budgets, clocks and the clean-null record beside the suspect one.

### Round 2 amendments (2026-12-05)

The Round 2 re-check (`docs/codex-critique.md`, "Re-check (Round 2)") found
six remaining objections. Each is resolved as follows.

**15.12 Selective skipping and recovery (objections 1 and 9; §8.2, §8.5,
§11.3, `docs/scoring.md` §6).** The old normalisation held only before the
data: once data moved δ's null probability from 0.6 to 0.4, even the optimal
report expected −0.18 class and −0.05 bound decimals, so skipping paid. Every
form now scores the paper minus the prior-only report R₀ on the same truth.
R₀ scores exactly 0 in every universe, and for any belief the optimal report
has nonnegative expected D, so honest publication weakly beats skipping
conditional on any data (the same case now expects +0.11 and +0.03). The bound
score's K and the value score's S are gone. The economy separates cash from
per-contract allowances that lapse, never pay fines, and lend rather than
give parts; errata pay no fee; fines can become debt. A notice therefore never
leaves more cash than the paper standing, even at the floor. A notice arrives
the next lab day and opens an erratum window of ⌈calendarDays/2⌉ lab days,
independent of the original calendar. Exploit bots for selective skipping and
for a retraction near the floor are added.

**15.13 Signed convection (objection 2; §4.4, §11.1).** v_c is a signed
velocity set by ΔT_h; Re, Ra and the OU correlation time use magnitudes; zero
flow is ΔT_h = 0, where both torque terms vanish. The steady torque is exactly
odd in ΔT_h, and the suite tests both heater orientations and both gradient
signs.

**15.14 Pressure and power calibration (objections 3 and 5; §4.4, §4.8,
§9.2 items 7 and 12, §12).** A plate's radiometric length is its smaller
in-plane face dimension, and issued cells print clearances that do not bind,
so the BROWNIAN mirror's P* is 3.4–34 Pa (it would be 45–450 Pa on its
thickness). Since 100 Pa can then sit at up to 61 % of the peak response, the
invariance pair is atmosphere and 1 kPa, and the spike scans 1 Pa to
atmosphere at both ends of Kn_pk. For LIGHT PRESSURE, the cooling curve gives
only C_b/G_b, electrical substitution gives absorbed watts, and the bolometer
now sits in the vane's own holder behind the same window and stop, so
transmission and intercepted fraction cancel; the bolometer's absorptance is a
datasheet term, and the vane's reflectance is measured on the reflected beam,
where the absorptance cancels.

**15.15 Acquisition and replay (objections 6 and 7; §2.4, §4.10–4.11,
§11.1).** Lab grids are powers of two in seconds, and device exposures and
sample periods are dyadic (eye 1/2 s; photo-recorder 1/64 s at up to 8 Hz), so
exposures are delivered exactly. Actions snap to grid points; observations
come from an exact Gaussian bridge on a fixed dyadic tree inside each cell,
with a per-cell exposure integrator in the state, so a node does not depend on
which other nodes are observed. There are no long noise steps: waits and
fast-forward walk the grid with the same keyed normals as a recorded run, so
the path after an unrecorded wait is identical (costs stated in §4.11). Noise
keys carry a component index for factors of any rank and a sub-grid address.
The suite compares unrecorded and recorded waits bit for bit, including the
later samples.

**15.16 Seal disclosure (objection 7; §2.5, §8.3).** A paper draws one
aggregate notice if any part fails; the notice does not name the part, and the
fine is the same. Part-by-part diagnosis waits for the reveal. The disclosure
is now the promised one bit per paper and per erratum.

**15.17 Validation (objection 10; §11.3, §13).** Seeds are split into dev
(tuning), validation (nightly, counts as tuning) and acceptance sets drawn
fresh from a pre-committed key at each freeze and run once; all pass criteria
are judged on acceptance. The diagnosis bot commits to an intervention from
the first record and the shop, then sees the resulting record before naming
the culprit.
