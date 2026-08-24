# Fractional Laplacian Discretization Error Analysis

A numerical study comparing real-space and Fourier-space discretizations of the one-dimensional fractional Laplacian applied to a Gaussian test function.

The analysis evaluates

$$
(-\Delta)^{\alpha/2} e^{-x^2}
$$

at \(x=0\), where the exact analytic result is available. This makes it possible to measure the numerical error of each discretization method directly.

![Comparison of real-space and Fourier-space continuum errors](figures/real_vs_fourier_continuum_error.png)

## Scientific objective

The project examines how discretization and finite-domain effects influence numerical approximations of a nonlocal fractional differential operator.

Three numerical approaches are compared:

1. A real-space nonlocal stencil.
2. Fourier Method A, using an analytic forward transform and numerical inverse transform.
3. Fourier Method B, using numerical forward and inverse transforms.

For each fractional order \(\alpha\), calculations are performed across multiple grid spacings \(h\) and domain sizes \(L\). Finite-domain behavior is fitted and extrapolated to estimate the remaining continuum-error offset \(B(\alpha)\).

The real-space calculation uses a restricted set of fine grid spacings, while the Fourier calculations use a wider range of \(h\) values. The complete parameter sets are documented in the notebooks and figure annotations.

## Main result

The two Fourier-space implementations agree closely throughout the tested range. Their estimated continuum errors remain substantially smaller than those obtained from the real-space discretization as \(\alpha\) approaches 2.

The comparison focuses on numerical accuracy. Computational speed is not evaluated.

## Repository structure

```text
fractional-laplacian-error-analysis/
├── README.md
├── requirements.txt
├── notebooks/
│   ├── 01_real_space_error_analysis.ipynb
│   ├── 02_fourier_space_error_analysis.ipynb
│   └── 03_compare_real_and_fourier.ipynb
├── results/
│   ├── real_space_B_alpha_results.csv
│   └── fourier_B_alpha_results.csv
└── figures/
    └── real_vs_fourier_continuum_error.png
```

## Reproducing the analysis

Clone the repository and enter the project directory:

```bash
git clone https://github.com/amo9393/fractional-laplacian-error-analysis.git
cd fractional-laplacian-error-analysis
```

Create and activate a Python environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Start JupyterLab:

```bash
jupyter lab
```

Run the notebooks in numerical order. The first two notebooks generate the CSV files in `results/`. The third imports those files and creates the final comparison figure in `figures/`.

## Numerical considerations

- The test function is \(e^{-x^2}\), evaluated at \(x=0\).
- The real-space and Fourier-space calculations use different grid-spacing ranges.
- Error bars represent uncertainties obtained from the fitted covariance estimates.
- The results are not intended as a general performance benchmark for every implementation of the fractional Laplacian.
- The observed real-space error near \(\alpha=2\) motivates further investigation of the discretization close to the singular region.

## Tools demonstrated

- Python scientific computing
- NumPy and SciPy
- Numerical Fourier transforms
- Nonlocal differential operators
- Nonlinear curve fitting
- Error analysis and continuum extrapolation
- Reproducible Jupyter workflows
- Scientific data visualization

## Acknowledgment

This analysis was developed in collaboration with Andrea Trombettoni as part of ongoing research on fractional Laplacian discretization.

## Author

Andrew Moyer
