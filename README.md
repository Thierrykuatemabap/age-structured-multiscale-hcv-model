# Mathematical Modeling and Analysis of Multiscale Dynamics in Hepatitis C Virus Infection

Numerical companion to the manuscript by **Dr. Djiofack Francis Etienne**, **Dr. Ndongmo Teytsa Hyacinthe** and **M. Kuate Mabap Thierry**.

How do macrophages and the time since a cell became infected shape the course of hepatitis C virus (HCV) infection within a host? The model links viral RNA inside liver cells to the populations of hepatocytes and macrophages and to the concentration of free virus. The notebook generates the trajectories, figures and tables from the model equations and the parameter values it specifies.

[Open the Jupyter notebook with its figures and tables](./hcv_multiscale_model.ipynb)

## Numerical experiments

- **Solver verification.** When the coefficients are independent of infection age, integration over age gives an exact six-equation system. The notebook uses this system to check the accuracy of the age discretisation. It also compares simulated treatment trajectories with the short- and long-term approximations of Rong et al. (2013).
- **Equilibria and stability.** In one exploratory parameter regime, trajectories approach either the infection-free equilibrium or an endemic equilibrium, depending on the initial conditions. The macrophage parameters in this experiment have yet to be estimated from data.
- **Parameter sensitivity.** Local elasticities measure the response near the baseline parameters. Latin hypercube sampling and partial rank correlations assess how the model thresholds and simulated viral concentrations at days 2 and 14 vary across the specified ranges.

## Reproduce the simulations

From the repository directory, run these commands in a Python 3 environment. The notebook uses `numpy.trapezoid`, available in NumPy 2.0 and later.

```bash
python -m pip install jupyterlab ipykernel "numpy>=2.0" scipy pandas matplotlib
python -m jupyterlab hcv_multiscale_model.ipynb
```

Run all cells from top to bottom in a fresh kernel. The first code cell sets the random seed to `0`, with 1,000 Latin hypercube samples and 500 bootstrap replicates. To save the figures (PNG and PDF), tables (CSV) and configuration (JSON), set `EXPORT = True` in the final results cell. It writes the files to `hcv_numerical_results/`.

## References used in the notebook

1. Rong, L., et al. (2013). Analysis of hepatitis C virus decline during treatment with the protease inhibitor danoprevir using a multiscale model. *PLoS Computational Biology*, 9(3), e1002959. [DOI](https://doi.org/10.1371/journal.pcbi.1002959)
2. Reinharz, V., Churkin, A., Dahari, H. & Barash, D. (2022). Advances in parameter estimation and learning from data for mathematical models of hepatitis C viral kinetics. *Mathematics*, 10(12), 2136. [DOI](https://doi.org/10.3390/math10122136)
