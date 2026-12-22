# apogee-stellar-parameters
Cannon-style generative model inferring stellar parameters from 1,854 APOGEE spectra, with MCMC uncertainty quantification.

# Inferring Stellar Parameters from APOGEE Spectra

Astron 128 (Astronomy Data Science Laboratory), UC Berkeley, Fall 2024.

A Cannon-style generative model that infers stellar labels, effective temperature, surface gravity, and chemical abundances ([Fe/H], [Si/Fe], [Mg/Fe]), from APOGEE spectra.

## Approach
- 1,854 APOGEE spectra with ASPCAP reference labels
- Weighted linear regression with quadratic features, fit per wavelength pixel
- MCMC sampling for uncertainty quantification on inferred labels

## Results
Scatter against ASPCAP labels: 130 K in Teff, 0.22 dex in log(g), 0.08 dex in [Fe/H].

## Honest limitations
- Overfitting risk given the feature count relative to training set size
- No reliable predictions above Teff 5000 K
- MCMC uncertainties likely underestimated
- Label degeneracy between temperature, gravity, and abundances

Full writeup: [ASTRON128_Lab_2.pdf](ASTRON128_Lab_2.pdf)
