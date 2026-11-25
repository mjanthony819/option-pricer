# Option Pricer

Black-Scholes closed form next to a Monte Carlo engine, converging live in the browser.
Part of a set of four quant projects; this one answers: how do we know the simulator is right?
When it lands on the formula.

Live: https://mjanthony819.github.io/option-pricer/

## What it does

- European call/put pricing with Black-Scholes, plus delta, gamma, vega, theta, rho
- Monte Carlo under risk-neutral geometric Brownian motion with antithetic variates
- Convergence chart: running MC estimate against the closed-form line as paths grow (10k - 200k)
- Simulated terminal price distribution
- No data feed needed; every input is a knob

## Stack

Single `index.html`. No frameworks, no build step, no API keys. Charts are hand-drawn on canvas.

## Honest note

European options only; American exercise and dividends are out of scope. Antithetic variates are the
one variance-reduction trick included, and the UI shows why it matters.

Built with AI assistance (Claude).
