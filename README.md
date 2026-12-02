# Fractional Laplacian Discretization Error Analysis

A numerical study comparing real-space and Fourier-space discretizations of the one-dimensional fractional Laplacian applied to a Gaussian test function, together with the LaTeX source of the paper that reports it.

The analysis evaluates

$$
(-\Delta)^{\alpha/2} e^{-x^2}
$$

where the exact analytic result is available, and measures the numerical error of each discretization in two ways: the error of the operator at $x=0$ (the "function error"), and the error of the second and fourth moments $M_2$ and $M_4$ of $u=(-\Delta)^{\alpha/2}e^{-x^2}$.

![Comparison of real-space and Fourier-space continuum errors](PaperFiles/figures/real_vs_fourier_continuum_error.png)

## Scientific objective

The project examines how discretization and finite-domain effects influence numerical approximations of a nonlocal fractional differential operator. Three numerical approaches are compared:

1. A real-space nonlocal stencil (zero extension outside the box $[-L, L]$).
2. Fourier Method A, using an analytic forward transform and a numerical inverse transform.
3. Fourier Method B, using numerical forward and inverse transforms (FFT).

For each fractional order $\alpha$ the error is computed on a grid of spacings $h$ and box sizes $L$. Each error is extrapolated in two stages, in $L \to \infty$ and in $h \to 0$, and the remaining offset $B(\alpha)$ is the quantity that is plotted and compared.

## Repository structure

```text
fractional-laplacian-error-analysis/
├── README.md
├── requirements.txt
├── PaperFiles/                 LaTeX source of the paper and the figures it includes
│   ├── iopconfser-template.tex
│   ├── iopconfser.cls
│   └── figures/
├── L_first_h_second/           analysis, box size L extrapolated first, then spacing h
│   ├── Sweep_Parameters_Lh.xlsx
│   └── gaussian/
├── h_first_L_second/           the same analysis with the order reversed (h first, then L)
│   ├── Sweep_Parameters_hL.xlsx
│   └── gaussian/
└── near_pv_cell/               quadrature error in the cells next to the singularity
```

Inside each order folder, `gaussian/` contains:

| Folder | Contents |
|---|---|
| `moment_error/real_space/` | `real_space_moment_sweep_*.ipynb`: sweeps and fits the function error and $M_2$, $M_4$ for the real-space operator |
| `moment_error/fourier_space/` | `fourier_space_moment_sweep_*.ipynb`: the same for Fourier Methods A and B |
| `overlays/` | `overlay_real_space_*.ipynb`, `overlay_fourier_space_*.ipynb`: plot $B(\alpha)$ for the function error, $M_2$ and $M_4$ from the sweep results |
| `function_error/` | older stand-alone function-error analyses and the second-derivative check at $\alpha=2$, kept for reference; the overlays do not read them |
| `higher_order_correction/` | study of a higher-order correction to the real-space operator |
| `*.nb` | Mathematica notebooks with the analytic results |

**File suffixes.** A suffix at the end of a file name says that it belongs to a two-stage sweep and in which order the fits are done: `_Lh` means the fit in $L$ is done first and then in $h$, `_hL` means $h$ first and then $L$. Files without a suffix are not two-stage sweeps. The older notebooks under `function_error/` and `higher_order_correction/` are always `_Lh`, including inside `h_first_L_second/`, because they were not changed.

## Settings shared by all six sweeps

The function error and the moments of the real-space and Fourier operators (six series in all) use the same grids and the same fit:

| | |
|---|---|
| $\alpha$ | 46 values: 1.05 to 1.90 in steps of 0.05, then 28 denser values up to 1.999. $M_4$ needs $\alpha>1.5$, so it has 36 values from 1.55 |
| $h$ | 14 values $a/16000$, $a=16,18,20,24,30,36,40,45,48,60,72,80,90,120$ (0.001 to 0.0075) |
| $L$ | 5 to 40, 30 values per $h$, roughly even in $1/L$ (in `h_first_L_second` the same 30 values at every $h$: $L=k\cdot0.045$) |
| fitted error | signed: numerical minus exact |
| fit in $L$ | $b+c\,L^{-\beta}$ with $\beta$ fixed: $\alpha$ (real-space function error), $1+\alpha$ (Fourier function error), $2\alpha-1$ ($M_2$), $2\alpha-3$ ($M_4$) |
| fit in $h$ | $b+A\,h^{p}$ with $p$ fixed: $2-\alpha$ (real space), 1 (Fourier) |
| method | ordinary least squares, unweighted, errors scaled by the residuals. No parameter is fitted inside a range |

Each fit has $b$, $c$ and $A$ free and the exponents fixed, so the fits are linear. The parameter table for each order is in `Sweep_Parameters_*.xlsx`.

## Finding on the order of the fits

Doing the $h$ fit before the $L$ fit gives exactly the same $B(\alpha)$ as the reverse order (differences about $10^{-15}$). With fixed exponents and a full rectangular grid the two orders are the same linear calculation. The error bars do differ, because each is the residual scatter of the last fit and leaves out the misfit of the first. See `h_first_L_second/`.

## Data files

The repository holds code and notebooks, not data. The sweep notebooks write their results (CSV files and plots) into a `results/` folder next to each notebook, and those folders are not tracked. To regenerate them, run the sweep notebook first and then the overlay notebook. In total a sweep takes about a minute for real space and about half a minute for Fourier space.

## Reproducing the analysis

```bash
git clone https://github.com/amo9393/fractional-laplacian-error-analysis.git
cd fractional-laplacian-error-analysis
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Then, in either order folder, run `gaussian/moment_error/real_space/real_space_moment_sweep_*.ipynb` and `gaussian/moment_error/fourier_space/fourier_space_moment_sweep_*.ipynb`, and then the two notebooks in `gaussian/overlays/`.

## Building the paper

With a LaTeX distribution installed:

```bash
cd PaperFiles
latexmk -pdf iopconfser-template.tex
```

## Acknowledgment

This analysis was developed in collaboration with Andrea Trombettoni as part of ongoing research on fractional Laplacian discretization.

## Author

Andrew Moyer
