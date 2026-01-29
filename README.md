# Nonlinear and Stochastic Optimization

This project solves two advanced optimization tasks:

- **Nonlinear optimization (ridge regression):**  
  Synthetic regression data with 100+ predictors are used to compare multiple solution approaches (analytical solution, `scipy.optimize.minimize` with several solvers, and custom implementations of gradient, Newton, coordinate gradient, and mini-batch gradient methods), including a constrained version with a linear equality constraint.

- **Stochastic programming (two-stage transportation problem):**  
  A transportation model with uncertain selling prices is formulated as a two-stage stochastic program in Pyomo. First-stage production decisions and second-stage transportation decisions are optimized over an increasing number of price scenarios, and classic risk/benefit measures such as EVPI and VSS are computed and interpreted.

## Files

- `Project.ipynb`: Main Jupyter notebook with all formulations, algorithms, and experiments.  
- `Project.html`: Compiled HTML report (download and open locally if GitHub cannot render it).
