# Proof Lessons

Recurring pitfalls from reviewed proofs. Check each before submitting.

## Quantifiers

- Fix points before choosing δ when δ may depend on them.
- Continuity at a point c: ∀ε ∃δ(ε, c) ∀x. δ depends on ε and c, not on x.
- Uniform continuity: ∀ε ∃δ(ε) ∀x₁, x₂. δ does not depend on any point.
- Uniform convergence: ∃N(ε) such that the bound holds ∀x. N does not depend on x.
- Introduce every variable before using it.
- Negate carefully: ∃ε>0 ∀δ>0 ∃x, y with |x−y|<δ and |f(x)−f(y)| ≥ ε.

## Choosing δ

- Never take a minimum over infinitely many δₙ. The infimum can be 0.
- Fix one index n instead (e.g. n = N+1), then use continuity of that single fₙ.
- Choose n before invoking continuity of fₙ.

## Sup and Inf

- Pass from "for all P₁, P₂" to sup and inf one variable at a time.
  1. Start with L(f,P₁) ≤ U(f,P₂) for all P₁, P₂.
  2. Fix P₂. U(f,P₂) bounds every L(f,P₁), so sup over P₁ gives L(f) ≤ U(f,P₂).
  3. This holds for every P₂, so L(f) is a lower bound of all U(f,P₂). Taking inf over P₂ gives L(f) ≤ U(f).
- NEVER write sup L ≤ inf U as a middle step of the chain. It is the claim, so the argument becomes circular.
- A strict bound on every element gives only ≤ for the sup or inf, unless the sup or inf is attained.
- Use the Extreme Value Theorem to attain sup and inf of a continuous function on a closed interval. Name the points: sup = f(x₁), inf = f(x₂).
- A closed interval contains both endpoints, so |x₁ − x₂| ≤ length, not <.
- State sup and inf over a named set (x ∈ Iᵢ). Never leave the set implicit.
- Prove sup inequalities. For |sup g₁ − sup g₂| ≤ sup |g₁ − g₂|:
  1. g₁(x) ≤ g₂(x) + |g₁(x) − g₂(x)| ≤ sup g₂ + sup |g₁ − g₂| for every x.
  2. Take sup over x: sup g₁ ≤ sup g₂ + sup |g₁ − g₂|.
  3. Swap g₁ and g₂.
- Show sup g is finite before defining f(g) = sup g. Cite the Extreme Value Theorem (continuous on compact [a,b]).
- Continuity on a metric space: fix the point g₁ first, then ε, then δ. If δ does not depend on g₁, say so (uniform continuity, Lipschitz).
- Never reuse d for both the metric and δ.

## Riemann Integrability

- Definition used: L(f) = sup over P of L(f,P), U(f) = inf over P of U(f,P). Integrable iff L(f) = U(f).
- Chain: L(f,P) ≤ L(f) ≤ U(f) ≤ U(f,P). The outer two follow from the definitions of sup and inf. The middle one needs a lemma.
- Lemma: L(f,P₁) ≤ U(f,P₂) for any partitions. Proof: take the common refinement. Refinement raises L and lowers U, and L(f,P) ≤ U(f,P) for one P.
- A partition P_ε depends on ε. Never conclude L(f,P) = U(f,P) for one fixed P.
- Conclusion: 0 ≤ U(f) − L(f) ≤ U(f,P_ε) − L(f,P_ε) < ε for every ε > 0, so U(f) = L(f).
- Continuous on [a,b] gives bounded, so sup and inf are finite. State it.
- Equal partition with n pieces has n+1 points x₁,…,x_{n+1}. Match the count of points, length, and sum limit.
- Check each interval Iᵢ has length (b−a)/n < δ so uniform continuity applies inside it.

## Uniform Limits

- Uniform limit theorem: uniform limit of continuous functions is continuous.
- Fix one n > N and use continuity of that single fₙ.
- Order: ε, then N (uniform in x), then n, then the point x₁, then δ(ε, x₁), then x₂ ranges freely.

## Derivatives and Fermat's Theorem

- Fermat's theorem: a max or min at an interior point where f is differentiable forces f′ = 0.
- State the hypothesis f is differentiable (at x₀ suffices). f′(x₀) = 0 has no meaning otherwise.
- Use ε = |f′(x₀)| in the definition of the derivative. Then the difference quotient keeps the sign of f′(x₀) for 0 < |h| < δ.
- Track the sign of h whenever multiplying or dividing by it.
  - h > 0 keeps the inequality.
  - h < 0 flips it.
- Choose h explicitly. State its sign and that it exists (e.g. h = δ/2 or h = −δ/2).
- f′(x₀) > 0: pick h > 0, get f(x₀+h) > f(x₀).
- f′(x₀) < 0: pick h < 0, get f(x₀+h) > f(x₀).
- Both cases contradict the max. Finish by trichotomy: f′(x₀) is not > 0 and not < 0, so f′(x₀) = 0.
- Do not call a case "similar" when the sign of h and the direction of inequalities change. Spell it out, or reduce it by applying the first case to −f.
- Keep e consistent across lines. If e = −f′(x₀), write that in every line that uses it.
- Global max means f(x₀) ≥ f(x) for all x. State whether max is global or local.

## Images, Preimages and Compactness

- Continuous image of a compact set is compact. Use the sequential definition.
- Proof shape: take a sequence (yₙ) in f(K). Choose xₙ ∈ K with f(xₙ) = yₙ. Extract a convergent subsequence xₙₖ → x ∈ K. Then yₙₖ = f(xₙₖ) → f(x) ∈ f(K).
- y ∈ f(K) means ∃x ∈ K with f(x) = y. It does not mean every x with f(x) = y lies in K.
- f(a) ∈ f(K) does NOT imply a ∈ K. Counterexample: f(x) = x², K = [0,1], a = −1.
- Put "xₙ ∈ K" inside the choice of xₙ. Never deduce it afterward from f(xₙ) ∈ f(K).
- f(x) ∈ f(K) because x ∈ K, not because f: X → Y.
- Write yₙₖ = f(xₙₖ) so it is clear the image sequence is a subsequence of (yₙ).
- Name the sequential characterization of continuity when passing limits through f.
- State which definition of compact you use. With sequential compactness, no equivalence needs citing.
- Heine–Borel is only for ℝⁿ: compact iff closed and bounded.
- In metric spaces: compact ⟺ sequentially compact ⟺ complete and totally bounded.
- Continuous maps preserve compactness forward (images), not backward (preimages).
- Preimage counterexample: f(x) = sin x on ℝ, K = [−1,1]. K is compact (Heine–Borel). f⁻¹(K) = ℝ since |sin x| ≤ 1, and ℝ is not compact because xₙ = n has no convergent subsequence.
- One valid counterexample proves a "no" answer. State the spaces, the map, why it is continuous, why K is compact, and why the preimage is not.
- Proper map: continuous f with f⁻¹(K) compact for every compact K. Example: x² on ℝ. Non-examples: sin, constants. Not needed in 18.100B unless the course defines it.

## Limits and the Squeeze Theorem

- End a limit proof with the limit statement: ∀ε ∃d such that 0 < h < d implies |g(h) − L| ≤ ε. Never end with an equality.
- Never "let ε → 0" for a fixed h. The bound holds only for h < d(ε), so h cannot stay fixed while ε shrinks.
- For fixed h > 0, inf and sup of f on [x, x+h] are generally not f(x). Example: f(t) = t, sup = x + h.
- Write lim only on lines where h varies. Drop it on lines where h is fixed.
- A bound on every element gives ≤ for the sup or inf, not <.
- Do not take limits of an inequality a(h) ≤ q(h) ≤ c(h) while assuming lim q exists. Use the squeeze theorem: if lim a = lim c = L, then lim q exists and equals L.
- Bounds with limits do not give existence. Example: q(h) = sin(1/h) lies in [−1, 1] and has no limit.
- Equalities between quotients for each fixed h are fine: if the last has a limit, so do the others.
- Treat h < 0 separately: use [x+h, x], and dividing by negative h flips inequalities. At endpoints only one sign exists, so the derivative is one-sided.
- Boundedness of f is irrelevant to differentiability of F. Differentiability is the existence of the limit.
- Name lower and upper sums distinctly (L and U). Use a dummy variable (t) different from the fixed point (x).

## Open Sets

- Open: ∀x ∈ O ∃r > 0 with B_r(x) ⊂ O. State the ambient space.
- Arbitrary unions of open sets are open. Index by an arbitrary set A, not 1 to n.
- Finite intersections of open sets are open. The proof takes a minimum of finitely many radii.
- Justify r = min{r₁, …, rₙ} > 0: a minimum of finitely many positive numbers is positive. This is the one use of finiteness.
- Justify B_r(x) ⊂ B_{rᵢ}(x) by r ≤ rᵢ.
- The proof fails for infinite intersections at the minimum. For ∩ₙ (−1/n, 1/n), the radii rₙ = 1/n have infimum 0.
- Arbitrary intersections fail: ∩ₙ (−1/n, 1/n) = {0}.
- Use the specific index in each step: x ∈ O_{α₁}, then O_{α₁} is open. The bound variable α ranges over A.

## Series

- Cauchy is a property of a sequence. For a series, apply it to the partial sums sₙ = ∑_{k=1}^n aₖ. Define sₙ (and tₙ = ∑ |aₖ|) explicitly.
- Series converges iff sₙ converges. Convergent in ℝ implies Cauchy.
- Cauchy criterion: ∀ε ∃N such that |∑_{n=m+1}^{k} aₙ| < ε for all k > m ≥ N.
- Index ranges: s_{N₁} − s_{N₂} = ∑_{n=N₂+1}^{N₁} aₙ for N₁ > N₂. N₁ − N₂ is a difference of indices, never a starting index.
- Avoid tails ∑_{n=N}^∞ unless convergence is shown. Use partial sums.
- |aₙ| ≥ 0, not > 0 (aₙ may be 0). Nonnegative terms let you drop the outer absolute value.
- Absolute convergence ⇒ convergence: Cauchy criterion for ∑|aₙ|, triangle inequality |∑ aₙ| ≤ ∑ |aₙ|, then Cauchy ⇒ convergent.
- Cite completeness of ℝ when concluding Cauchy ⇒ convergent.

## Finite Covers and Total Boundedness

- Cov_r(H) = min number of balls B_r(cᵢ) with cᵢ ∈ H and H ⊂ ∪ B_r(cᵢ). Write the containment as H ⊂ ∪, never "in H".
- Grid cover: N pieces of [0,1], M pieces of [−1,1]. Choose N and M as functions of r alone, never of f.
- Domain grid: xᵢ = i/N. Every x has some xᵢ with |x − xᵢ| ≤ 1/N. Make 1/N small, never 10/r.
- Range grid: yⱼ = −1 + 2j/M covers [−1,1]. Check the grid reaches both ends (−1 + j/M stops at 0).
- Box height equals the grid spacing. Two values in one box differ by at most that spacing.
- σ : {0,…,N} → {0,…,M} gives (M+1)^(N+1) maps. Outputs-to-the-power-of-inputs.
- Hölder exponent 1/2: |f(x) − f(xᵢ)| ≤ (1/N)^(1/2). Need (1/N)^(1/2) < r/3, so N > 9/r², not N ~ 1/r.
- Three-term split: |f(x) − g(x)| ≤ |f(x) − f(xᵢ)| + |f(xᵢ) − g(xᵢ)| + |g(xᵢ) − g(x)|. Bound each by r/3.
- Sanity check constants with a small r (e.g. r = 0.1). A bound like 10/r < r is false for r < 1.
- Apply Hölder or equicontinuity only to functions known to be in H. Intersect each box with H: S_σ ∩ H.
- Skip σ with S_σ ∩ H = ∅. Pick fσ ∈ S_σ ∩ H as the center. Centers must lie in H.
- If diam(S_σ ∩ H) < r and fσ ∈ S_σ ∩ H, then S_σ ∩ H ⊂ B_r(fσ).
- Every f ∈ H lies in some S_σ: round each f(xᵢ) ∈ [−1,1] into a box.
- Write exponents as ^(1/2). Hölder gives ≤.
- After changing one constant (N or M), re-derive every bound that uses it.
- Check each bound for all r > 0, not just small r. Example: 2/M < r²/9 is < r/3 only for r < 3.
- Large r: H ⊂ B_r(0) when r > 1 (since |f| ≤ 1), so Cov_r(H) = 1. Handle it separately, or choose constants that work for every r.
- Codomain of σ is {0,…,M−1} when the box is [y_σ(n), y_σ(n)+1]. y_{M+1} is undefined. Count is then M^(N+1).
- State the claim for the set you prove it for: H ∩ S_σ ⊂ B_r(fσ), not S_σ ⊂ B_r(fσ). Then H = ∪_σ (H ∩ S_σ).
- Pointwise bound < r gives sup ≤ r, not < r. Put the bound as a constant independent of x: d(f,g) ≤ c < r.

## Extreme Value Theorem

- Part 1 (bounded above): negate. ∀M ∃x with f(x) > M. Choose xₙ ∈ [a,b] with f(xₙ) > n.
- Name the contradiction: f(xₙₖ) → f(x) ∈ ℝ makes the sequence bounded, but f(xₙₖ) > nₖ ≥ k is unbounded.
- Cite: convergent sequences are bounded. Subsequence indices strictly increase, so nₖ ≥ k and nₖ → ∞.
- Part 2 (attained): s = sup f is finite and the set is nonempty (a ≤ b).
- Choose xₙ with f(xₙ) ∈ (s − 1/n, s]. It exists because s − 1/n is not an upper bound.
- Squeeze theorem gives f(xₙ) → s. Name it.
- Bolzano–Weierstrass: (xₙ) ⊂ [a,b] is bounded. The limit c stays in [a,b] because [a,b] is closed.
- Finish: f(xₙₖ) → f(c) by continuity, and f(xₙₖ) → s as a subsequence of a convergent sequence. Limits are unique, so f(c) = s.

## Standard Arguments

- ε/3 argument: split |f(x)−f(y)| ≤ |f(x)−fₙ(x)| + |fₙ(x)−fₙ(y)| + |fₙ(y)−f(y)|. Bound each term by ε/3.
- Sequence argument for uniform continuity: negate, pick xₙ, yₙ with |xₙ−yₙ| < 1/n, take a convergent subsequence, show yₙₖ → c, apply continuity.

## Cited Theorems

- Bolzano–Weierstrass: a bounded sequence has a convergent subsequence. The limit stays in [a,b] because [a,b] is closed.
- State why nₖ → ∞ (strictly increasing) before concluding 1/nₖ → 0.
- Use the sequential characterization of continuity when passing f through limits.
- Name the theorem when citing it.

## Conclusions

- State the contradiction or goal explicitly. For example: pick K with |f(xₙₖ)−f(yₙₖ)| < ε, contradicting ≥ ε.
- End a pointwise argument with "since x₁ was arbitrary".
- State the domain and codomain of every function.

## Proof Idea

- Make the stated idea match the proof.
- Finish every sentence.
