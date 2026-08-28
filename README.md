# Neural-network surrogate for full-spectrum feedback optimization

## Purpose

This repository accompanies the manuscript:

> *Noise-aware derivative feedback of a harmonic oscillator under quantum-limited position measurement*

Author: Vedran Vujnović

It contains the neural-network surrogate used for rapid, first-pass estimates of the full-spectrum feedback optimum. The full-spectrum numerical optimizer remains the reference calculation for final parameter refinement.

## Contents

- **NN_surrogate_minimal.ipynb** — complete training, held-out evaluation, and parity-plot workflow.
- **data/nn_surrogate_dataset_fresh_simple.npz** — verified 700-sample full-spectrum optimization dataset.
- **data/train_test_indices.npz** — exact outer training and held-out test indices.
- **models/** — fitted occupation, gain, and cutoff MLP regressors and their fitted input and target scalers.
- **figures/fig_nn_surrogate_parity_minimal.png** — three-panel held-out parity figure.
- **requirements.txt** — pinned Python dependencies used for the verified results.
- **CITATION.cff** — citation metadata.

## Dataset

The dataset contains 700 full-spectrum optimization samples. A shuffled 80/20 outer split with random_state=123 gives 560 training samples and 140 held-out test samples.

The four neural-network inputs, in column order, are:

1. log10(n_th + 1/2)
2. log10(Sxx_imp)
3. eta
4. log10(omega_meas / omega0)

The three logarithmic targets, in column order, are:

1. log10(n_eff_min)
2. log10(gamma_fb_star)
3. log10(omega_f_star)

The targets are outputs of the full-spectrum numerical optimizer, not the high-Q analytic approximation.

## Models

Three independent scikit-learn MLPRegressor models are used. All have hidden layers (128, 128, 64). The occupation and gain regressors use ReLU activation with Adam, while the cutoff regressor uses tanh activation with L-BFGS.

During development, the cutoff architecture was selected by validation MAE using an inner shuffled 448/112 split of the outer-training data (random_state=456). The final cutoff regressor distributed here was freshly initialized and retrained on all 560 outer-training samples.

Each *_model.joblib file contains the fitted MLP operating in standardized coordinates. Its matching *_X_scaler.joblib and *_y_scaler.joblib files are the actual fitted input and target scalers required for inference. Only load joblib files obtained from a trusted source.

## Reproduction

Using Python 3.12, from the repository root:

    python -m venv .venv

Activate the environment using the command appropriate for your operating system, then run:

    python -m pip install -r requirements.txt
    jupyter notebook

Open and run **NN_surrogate_minimal.ipynb** from top to bottom. The notebook trains all three regressors, calculates the held-out metrics, and regenerates **figures/fig_nn_surrogate_parity_minimal.png**.

## Reported held-out results

All values below are evaluated on the 140-sample held-out test set only.

| Target | MAE in log10 units | Multiplicative factor |
| --- | ---: | ---: |
| n_eff_min | 0.194039 | 1.563 |
| gamma_fb_star | 0.370650 | 2.348 |
| omega_f_star | 0.461559 | 2.894 |

## Use of the surrogate

The surrogate is intended for first-pass estimates and parameter-space localization. It is not a substitute for final full-spectrum numerical optimization.

## Citation

If you use this repository, please cite the accompanying manuscript and the archived Zenodo release.

Version v1.0.0 is permanently archived on Zenodo:

https://doi.org/10.5281/zenodo.22144432

## License

The code and accompanying release materials are provided under the [MIT License](LICENSE).
