# SixthDecimal

A measurement game played on torsion balances. Each career seals its own
universe: G, N_A (and so k_B and e), c, a possible inverse-square deviation δ,
a possible equivalence violation, and material susceptibilities. They are drawn
from a seed that nobody has seen. You build apparatus in a simulated room, read
strip charts, and publish `value ± u`. Proper scoring rewards tight, honest
intervals. A paper more than 3σ from the truth is retracted. The truth is
revealed only when you lock your career.

The room has no noise slider. Every wiggle in a trace comes from a modelled
mechanism, and each one has a physical countermeasure:

- convection
- microseisms
- stray fields and dust
- radiometric gas forces, which get worse as you start pumping
- fibre creep
- Brownian motion

The game is a sibling of [MachineEpsilon](../MachineEpsilon/DESIGN.md). It is a
static web app with no build step and no server, and its simulation core runs
under node.

Status (2026-12-05): design only, no code yet.

- [`DESIGN.md`](DESIGN.md): the full design. It covers hidden constants and the
  seal (§2), room and parts (§3), equations (§4), disturbances and
  countermeasures (§5), screen and analysis bench (§6–7), scoring (§8), the
  14-contract campaign (§9), code layout (§10), verification (§11) and risks
  (§14).
- [`docs/scoring.md`](docs/scoring.md): why the scores are proper.
- **Start with slice 0 (DESIGN §12):** one blind WEIGH THE EARTH experiment,
  in which warm source masses bias G and the issued controls (heater jackets,
  equilibrated versus handled masses, remote versus hand moves) can expose it.
  Build it with its bots and the contract suite, then playtest it blind. A
  headless BROWNIAN feasibility spike runs alongside; SPRING and LOADED BEAM
  follow in slice 1.
- [`docs/codex-critique.md`](docs/codex-critique.md): the design review;
  DESIGN §15 lists how each objection was resolved.

**Developer-blind rule.** The user may play a real career blind while agents
build the game. Never decode a real save, and never print sealed constants or
instance values in chat, commits or docs. Tests use open seeds only. See
DESIGN §2.5.
