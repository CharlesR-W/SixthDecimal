# Scoring: propriety notes (DESIGN §8)

Revised 2026-12-05 after the Codex review. The earlier notes printed the wrong
sign for the log density, extrapolated the retraction incentive, and missed
that the value and bound scores were unbounded on the zero atom of the δ and η
priors. Each contract now has one preassigned form (DESIGN §8.1).

Revised again after the Round 2 re-check. Normalising only the prior
expectation did not stop *selective* skipping: the choice to publish is made
after the data. Every form now scores the paper relative to the prior-only
report R₀ on the same truth (§0), which makes honest publication weakly better
than skipping conditional on any data (§6).

Notation: ℓ = log₁₀. "Proper" means the expected score, under the player's own
belief, is maximised by reporting that belief's target quantity; "strictly"
means uniquely.

## 0. The relative score

For a form with proper score s, the paper's decimals are

    D = s(report, x) − s(R₀, x)

where R₀ is the best report the printed prior alone supports, fixed per
contract. The subtracted term depends only on the truth x, so D is proper
whenever s is. Two consequences:

- R₀ scores exactly 0 in every universe, so "decimals" measure what the paper
  adds to the prior, paper by paper.
- For any belief Q, R₀ is an allowed report, so the report r* that is optimal
  under Q satisfies E_Q[s(r*, x)] ≥ E_Q[s(R₀, x)], that is E_Q[D(r*)] ≥ 0,
  with equality only when r* = R₀ for a strictly proper s. This holds for the
  belief the player holds *after* seeing their data, whatever it is.

## 1. Value papers (priors with no atom)

Publish μ ± u. With z = (x − μ)/u, the underlying score is the base-10
Gaussian log score

    s(μ, u; x) = −ℓ u − z²/(2 ln 10) = ℓ N(x; μ, u) + ℓ√(2π)

that is, **+**log₁₀ of the Gaussian density, plus a constant. For any belief
about x with mean m and finite variance σ²,

    E[s] = −ℓ u − (σ² + (m − μ)²) / (2 u² ln 10)

which is maximised uniquely at μ = m and u = σ, whether or not the belief is
Gaussian. The value form is never used where the prior has an atom: there the
log density is unbounded and 0 ± (tiny) has unbounded expected score.

**Relative form.** R₀ is the best prior-only Gaussian report, μ = m_P and
u = σ_P (the prior's mean and standard deviation). With z_P = (x − m_P)/σ_P,

    D = ℓ(σ_P/u) − (z² − z_P²)/(2 ln 10)

Under the prior, E[z_P²] = 1, so this equals the earlier score
ℓ(S/u) − z²/(2 ln 10) with S = √e σ_P, plus (z_P² − 1)/(2 ln 10): a
universe-dependent offset with prior mean zero. (Strictly, the best
prior-only report in the Gaussian form is (m_P, σ_P) for any prior with
finite variance, by the expectation above.) For G (log-uniform
4–11 × 10⁻¹¹): m_P = 6.92×10⁻¹¹, σ_P = 2.00×10⁻¹¹, and z_P ranges from −1.46
to +2.04 over the prior. A paper at 1 % of a truth near 6.9×10⁻¹¹ scores
1.46 − z²/(2 ln 10) (1.24 in expectation for an honest σ); at 0.1 %, one
decimal more. Similar for N_A and c.

## 2. The retraction fine

A notice (|z| > 3) costs a cash fine. Suppose the fine were worth C decimals
and the player's error is honestly Gaussian with standard deviation σ. With
s = u/σ:

    E[D](s) = ℓ(σ_P/σ) − ℓ s − 1/(2 s² ln 10) + E[z_P²]/(2 ln 10) − 2C Φ(−3s)

The reference term does not depend on s, so the relative form leaves the
optimum unchanged.

The first-order condition is

    (1/ln 10)(1/s³ − 1/s) + 6C φ(3s) = 0

Solved numerically: s* = 1.014 (C = 0.5), 1.026 (C = 1), 1.061 (C = 3). The
earlier "+9 % at C = 3" came from a first-order extrapolation about s = 1; φ(3s)
falls quickly, so the exact optimum is smaller. Neither number predicts the
real game: the fine is cash, cash buys future equipment, and fees, deadlines,
optional stopping and purchases all interact. The career bots measure the
effective incentive (DESIGN §11.3). Fees no longer depend on claimed precision,
so no cash ever rewards a small u.

The notice rule |z| > 3 is a rule, not a probability statement. For a
non-Gaussian error distribution with the reported mean and standard deviation,
the false-alarm rate is not 0.27 %.

## 3. Null papers (δ, η: an atom at zero)

The report has two parts, both required.

### 3.1 Class

Probabilities p = (p₋, p₀, p₊) for x < 0, x = 0, x > 0. With o the indicator
of the true class and prior class probabilities π:

    D_class = (Σ_k (π_k − o_k)² − Σ_k (p_k − o_k)²) / B₀,    B₀ = 1 − Σ_k π_k²

R₀ = π. The Brier score is strictly proper, and the difference and the
positive scale 1/B₀ keep that. B₀ is the prior's expected Brier score, so a
unit of D_class is "one prior-only Brier score". For any belief Q,
E_Q[D_class(Q)] = Σ_k (π_k − Q_k)² / B₀ ≥ 0. δ: π = (0.2, 0.6, 0.2),
B₀ = 0.56, and D_class lies in [−3.14, 1.86]. η: π = (0.15, 0.7, 0.15),
B₀ = 0.465.

### 3.2 Bound

X ≥ 0 is a 95 % upper bound on y = |x|; X = 0 is allowed. With
g(v) = ℓ(v + X_c):

    D_bound = g(X₀) − g(X) − 20 · [max(0, g(y) − g(X)) − max(0, g(y) − g(X₀))]

where X₀ is the prior's 0.95 quantile of y (R₀). Up to the truth-only term,
this is the earlier K − g(X) − 20 · max(0, g(y) − g(X)), so the propriety
argument below applies unchanged.

**Why it is proper.** For τ = 0.95, the generalised piecewise-linear quantile
score

    L(X, y) = (1{y ≤ X} − τ)(g(X) − g(y))

is consistent for the τ-quantile of y whenever g is nondecreasing, and
strictly so when g is strictly increasing (Gneiting 2011, "Making and
evaluating point forecasts", JASA, on generalised piecewise-linear scores). Then −L/(1 − τ) − g(y) + K equals
D_bound in both cases:

- y ≤ X: −(g(X) − g(y)) − g(y) + K = K − g(X)
- y > X: −19(g(y) − g(X)) − g(y) + K = K − g(X) − 20(g(y) − g(X))

The added −g(y) + K depends only on the truth, so it does not change the
optimal report; nor does subtracting the same expression at X₀, which turns
it into D_bound and cancels K.

**The atom.** Away from atoms, ∂E[D_bound]/∂g(X) = −1 + 20 P(y > X), which is
zero where P(y > X) = 0.05. At X = 0 the right-hand slope is
−1 + 20(1 − p₀), where p₀ is the player's posterior probability that y = 0. If
p₀ ≥ 0.95, it is ≤ 0, so X = 0 is optimal and the score is finite. Because
g(0) = ℓ X_c is finite, every term is defined on the atom.

**The old score, for comparison.** It had X_c = 0, so g = ℓ. For X below the
smallest positive y in the posterior, its expected score has leading term
(20p₀ − 19) ℓ(1/X). That diverges as X → 0 when p₀ > 0.95, is flat at
p₀ = 0.95, and ℓ y was undefined on the atom. Together with the old erratum
rule, which replaced a bad score with the erratum's score minus one, this let a
no-data report of 0 ± (tiny) earn unbounded expected score.

**Constants.** X_c is one tenth of the smallest nonzero prior magnitude. X₀
is the prior's 0.95 quantile of |x|. All values are by quadrature over the
printed prior; the suite recomputes them.

| | X_c | X₀ | max D_bound (where) | max with y = 0 | E[D_bound] at X = 0, no data |
|---|---|---|---|---|---|
| δ | 10⁻⁶ | 1.47×10⁻³ | 5.88 (X = y = 3×10⁻³) | 3.17 | −14.6 |
| η | 10⁻¹² | 7.9×10⁻⁹ | 11.0 (X = y = 3×10⁻⁸) | 3.90 | −12.3 |

The maximum occurs where the truth sits at the top of the prior: R₀'s bound
is exceeded by a factor of two and takes the 20× penalty, and a measured bound
is credited with the difference. The minimum is also finite (−60 for δ at
X = 0, y = 3×10⁻³). The earlier table printed X₀ = 8.1×10⁻⁹ for η; the
quantile of the printed prior is 7.9×10⁻⁹.

**Conditional check.** Take a posterior with null probability p_n, the prior's
symmetric sign and its conditional magnitude, and report the optimal X (the
posterior 0.95 quantile). Expected D_bound for δ: +0.026 at p_n = 0.4, +0.077
at 0.2, +0.077 at 0.8, +1.83 at 0.97. Under the old prior-normalised score the
first two were −0.052 and −0.077, so skipping beat honest publication.

### 3.3 Together

D_null = D_class + D_bound. Each part is proper for a different quantity of
the same belief (the class probabilities and the 0.95 quantile of |x|), so the
sum is proper for the pair, and both parts are bounded over the prior. A
no-data report of p₀ = 1 and X = 0 on δ has expected D_null = −0.43 − 14.6 ≈
−15, against exactly 0 for the prior-only report. At p_n = 0.4 the optimal
report expects +0.107 (class) + 0.026 (bound) > 0, against −0.179 − 0.052
under the old score.

**Notices.** Class: the true class had p < 0.003. Bound:
y + X_c > 2(X + X_c), that is g(y) − g(X) > ℓ2. A null paper draws one notice
if either part fails and the notice does not say which (§7). Again these are
rules; a 95 % bound says nothing universal about the chance of exceeding 2X.

## 4. Category (RETRACTION's mechanism)

As §3.1, over the listed mechanisms with the contract's prior π.

## 5. Contracts with several parts

A contract's D is the mean of its quantities' D (EQUIVALENCE's two pairs,
BISMUTH's two samples), or ½ D(constant) + ½ D(apparatus observable) for an
independent-method contract. Means and sums of proper scores for separately
reported quantities are proper.

## 6. Errata, skipping and lock

- **Errata never replace a score.** The original paper keeps its D. The
  erratum is a separate record (corrected, withdrawn or abandoned) with its own
  D, shown at the reveal and never added to ΣD. A deliberate first retraction
  therefore gains no decimals directly.
- **Nor does it gain cash.** A corrected erratum pays no fee. A contract's
  stipend is an allowance that lapses at close, cannot pay a fine, and lends
  rather than gives parts; fines come out of cash and can become debt against
  later fees (DESIGN §8.5). So, for any later sequence of actions, a paper
  that draws a notice leaves cash lower by the fine than the same paper
  standing, at the allowance floor or above it, and cannot buy equipment for
  later decimals. The erratum window is ⌈calendarDays/2⌉ lab days from the
  notice, which arrives the next lab day, whatever day the paper was published.
- **Skipping, selective skipping and early lock.** An unpublished or
  subcontracted contract scores 0, exactly what R₀ scores. By §0, for whatever
  belief the player holds after their data, the honest report has
  E_Q[D] ≥ 0. Deciding whether to publish *after* seeing the data therefore
  cannot raise expected ΣD over always publishing honestly, and neither can
  locking early. The earlier argument averaged over data before the decision
  to publish, which is why it missed this. A player who is overconfident can
  still lose; that is the point.
- **Universe luck.** The attainable D on a null contract depends on whether
  the universe is zero or nonzero, and the relative score widens that spread
  (§3.2 table). The reveal shows the intended bot's D in the same universe
  beside the player's.

## 7. What is shown before lock

Only the standing and `claimed`: ℓ(σ_P/u) for a value; g(X) and the class
probabilities for a null. Claimed is a function of the report alone. The
scored terms stay sealed until career lock, so the player cannot invert the
score to find the truth. The standing is **one aggregate bit per paper**: a
paper with several scored parts (a null's class and bound, two pairs or two
samples, a constant and an apparatus observable) draws a single notice if any
part fails, the notice does not name the part, and the fine does not depend on
it. With one bit per erratum, that is the whole disclosure along one
forward-only history (DESIGN §2.5).
