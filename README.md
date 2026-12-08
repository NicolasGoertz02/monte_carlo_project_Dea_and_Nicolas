# Monte Carlo Integration and Applications in Data Science

**Dea Gelashvili & Nicolas Goertz** · Numerical Methods in Calculus and Algebra · CEU, Fall 2026

## What's in this repo
- `monte_carlo_project.ipynb`: all code, experiments and figures
- `monte_carlo_DeaNicolas.pdf`: presentation slides (PDF)
- `monte_carlo_DeaNicolas.pptx`: presentation slides (PowerPoint)

## What we did
We ask when random sampling beats the grid-based quadrature rules from the course (midpoint, trapezoid, Simpson).

1. **1D:** we integrate e^x on [0,1] and check that the convergence rates match the theory (N^-2, N^-4 for the grid rules, N^-1/2 for Monte Carlo).
2. **More dimensions:** we use a product of sines with exact integral 1 in every dimension and compare all methods for d = 1 to 10, both as error vs. N and with a fixed budget of ~65,000 evaluations. Grid rules get worse quickly with d, Monte Carlo does not, and quasi-Monte Carlo (scrambled Sobol points) is the most accurate from d ≈ 3 on.
3. **Application:** we train a logistic regression on the breast cancer dataset (30 features) and compute its expected prediction when the input is noisy. This is a 30-dimensional integral. We check Monte Carlo and quasi-Monte Carlo against an exact 1D reference and look at how noise changes the predicted probabilities.

To run it, open the notebook and run all cells. It needs numpy, scipy, scikit-learn and matplotlib.

## GenAI Declaration
We used Claude (Anthropic) for:
- finding and checking literature references
- summarizing background material
- formatting the PowerPoint slides
- help with the code when we were stuck (debugging and implementation questions)
- reviewing the finished slides and script, and correcting factual errors in them so they match the notebook's results (e.g. crossover dimensions, QMC accuracy)

The project idea, the experiments, the analysis, the interpretation of the results and the presentation are our own work and we checked everything the AI suggested before implementing it in parts.
