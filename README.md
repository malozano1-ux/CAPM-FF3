# CAPM vs. Fama-French 3-Factor Model

Regression analysis comparing the Capital Asset Pricing Model (CAPM) and the Fama-French Three-Factor Model across six NASDAQ-listed tech stocks: Eventbrite (EB), BlackLine (BL), Microchip Technology (MCHP), Forge Global (FRGE), Align Technology (ALGN), and Zoom (ZM).

## Overview

- **Course:** Stats 101A — Applied Regression Analysis, UCLA
- **Tools:** R (`ggplot2`, `broom`, `patchwork`)
- **Date:** March 2024

## Methods

For each of the six stocks, I estimated:
- **CAPM:** single-factor regression against the NASDAQ excess return
- **FF3:** three-factor regression adding SMB (Small Minus Big) and HML (High Minus Low) to CAPM

SMB and HML factors were constructed manually from the six stocks by categorizing them by market cap (small/mid/big) and book-to-market ratio (high/low). Full regression diagnostics (residuals vs. fitted, Q-Q, scale-location, leverage) were run for all 12 models.

## Key Findings

- **FF3 substantially improved model fit for several stocks:** EB's adjusted R² jumped from 33% (CAPM) to 73% (FF3); FRGE's went from 26% to 66%
- **CAPM R² ranged from 26–62%**, suggesting market risk alone is insufficient for these tech stocks
- **HML (value factor) was the most consistently significant factor** — high book-to-market stocks (EB, BL, MCHP) had positive B3 coefficients; low book-to-market stocks (FRGE, ALGN, ZM) had negative ones, confirming the value premium hypothesis
- **SMB (size factor) was only significant for large-cap stocks** (MCHP: B2 = -0.085, ZM: B2 = -0.128), failing to confirm the size premium for small and mid-cap stocks in this sample
- **Significant negative alphas** found for EB and ZM under both models, suggesting these stocks may be mispriced relative to their factor exposures

## Files

| File | Description |
|---|---|
| `Final_Project.Rmd` | Full analysis with all 12 regression models and diagnostics |
| `Final_Project.pdf` | Rendered report with results and interpretation |
| `FINAL PROJECT.csv` | Dataset: daily excess returns for 6 stocks + NASDAQ, SMB, HML factors |

## Full Report

[View on portfolio →](https://manuela-lozano.netlify.app/projects/capm-ff3.html)
