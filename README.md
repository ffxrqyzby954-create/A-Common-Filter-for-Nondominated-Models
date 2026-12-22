# A Common Filter for Nondominated Models

**Zhouding Liu** · Preliminary Research Draft — Version 1.0 · December 22, 2026

[Read the paper](A_Common_Filter_for_Nondominated_Models.pdf) · [LaTeX source](A_Common_Filter_for_Nondominated_Models.tex)

When several pricing models remain possible, a dealer may still be able to use one exact conditional price for every claim. The paper characterizes when a single Borel posterior works under all the models.

## Results

- For a weakly compact convex family of joint laws on Polish spaces, compare the posteriors of each pair on the overlap of their observation laws. With a compact exhaustion, the test applies to pairs of mixtures on each piece.
- Continuous kernels supported on finite state sets approximate the common posterior almost surely under every model. A failure of the test gives a quantitative lower bound on worst-case conditional pricing error.
- For continuous observations, compatibility at a countable dense set of dates yields a common càdlàg posterior at every stopping time in the right-limit observation filtration with common null sets adjoined.

## Scope

[D43 in the earlier MathFinLib survey](https://github.com/formal-applied-math/mathfinlib/blob/main/docs/open-problems.md) asks about filtering under ambiguity. Exact simultaneous Bayes posteriors are studied here. The paper distinguishes this criterion from penalized filtering and gives counterexamples to extending the pair test to arbitrary closed convex families.

**Keywords** · statistical sufficiency, model uncertainty, filtering, conditional pricing, nondominated models.

## Build

Run `latexmk -pdf A_Common_Filter_for_Nondominated_Models.tex` with a standard LaTeX distribution. The bibliography is embedded.
