# bnv-running

This wiki is designed to help you get started with the bnv-running project.


This project numerically solves the coupled differential equations for Wilson coefficients and gauge/Yukawa couplings in the context of effective field theory (EFT) scenarios. It uses Python and `scipy`'s ODE solver to evolve parameters across energy scales.

## 📚 Content
- ### [Home](Home.md)
   - #### [Getting Started](Home.md#getting-started)
   - #### [Project Structure](Home.md#project-structure)
   - #### [Documentation](Home.md#documentation)
      - [How to Define New Couplings at different Energy Scales?](Home.md#how-to-define-new-couplings-at-different-energy-scales)
      - [How to define the initial values?](Home.md#how-to-define-the-initial-values)
      - [Gamma Matrix Function](Home.md#gamma-matrix-function)
- ### [Differential Equations](Differential-Equations.md)
   - [`couplings_de()`](Differential-Equations.md#couplings_de)
   - [`wc_de()`](Differential-Equations.md#wc_de)
- ### [Evolution Function](Evolution-Function.md)
   - [`evolve()`](Evolution-Function.md#evolve)


## 🚀 Getting Started
**Clone the repository**:
   ```bash
   git clone https://github.com/rp-winter/bnv-running.git
   cd bnv-running
   ```

### 🛠️ Requirements

Install all dependencies with:

```bash
pip install -r requirements.txt
```

## 📁 Project Structure
```
bnv-running/
├── bnv_running/ 
│   ├── bnv_running.py                # Main driver for RGE evolution
│   ├── differential_equations.py     # Defines the system of differential equations
├── n-n_bar-oscillation/
│   ├── results/                      # Output plots and data
│   ├── plot.py                       # Visualization tools
│   ├── wc_evol_and_lambda.ipynb      # Jupyter notebook with example use case
├── requirements.txt                  # Python dependencies
```

# 📖 Documentation

_A working example is provided in the Jupyter notebook `n-n_bar-oscillation/wc_evol_and_lambda.ipynb`._

The `bnv_running/differential_equations.py` file contains the of the Differential Equations (DEs) that govern the evolution of the parameters. You can modify these equations to suit your specific EFT scenario.

The [`evolve()`](Evolution-Function.md#evolve) function in `bnv_running/bnv_running.py` is the main entry point for running the numerical evolution of Wilson coefficients and couplings. It evolves the couplings and Wilson coefficients from a starting energy scale to a final energy scale `E_END`. 

## How to Define New Couplings at different Energy Scales?

The N, J, K, and L values determine the number of new physics terms in each coupling. 

- N: The number of new physics terms in the Yukawa couplings.
- J: The number of new physics terms in the $g_1$ gauge coupling.
- K: The number of new physics terms in the $g_2$ gauge coupling.
- L: The number of new physics terms in the $g_3$ gauge coupling.

If N or J or K or L is zero, it means that only the Standard Model (SM) contributions are considered for that coupling.

If N or J or K or L is equal to -1, it means that the corresponding coupling is not present.

Therefore, at a given energy scale, we need to define the value of N, J, K, and L. Then,
 - $y_{un}$ and $y_{dn}$ are lists of values of the Yukawa couplings for each new physics term.
- $g_{1j}$, $g_{2k}$, and $g_{3l}$ are lists of values of the gauge couplings for each new physics term.

There can be new physics introduced in the couplings at different energy scales `E_TRANS`, so the values of N, J, K, and L can change with the energy scale. 

The first element of the `E_TRANS` list is the starting energy scale. The energy scale upto which the evolution is performed is defined by `E_END`. 

The initial values of the couplings and Wilson coefficients at the start of the evolution are to be passed on to the [`evolve()`](Evolution-Function.md#evolve) function. Along with these, whenever a new physics term is introduced, the corresponding initial value of the coupling needs to be introduced. 

For example:
```python
E_END
E_TRANS = [91.19e9, 20e12, 30e12, 40e12]  # Energy scales in GeV

NJKL_val = [
      [0, 0, 0, 0], # N, J, K, L from E_TRANS[0] to E_TRANS[1] ( Region 1 )
      [1, 1, 0, 1], # N, J, K, L from E_TRANS[1] to E_TRANS[2] ( Region 2 )
      [1, 0, 1, 2], # N, J, K, L from E_TRANS[2] to E_TRANS[3] ( Region 3 )
      [1, 2, 1, 1], # N, J, K, L from E_TRANS[3] to E_END ( Region 4 )
]

```

## How to define the initial values?

The initial values of the wilson coefficients is straightforward. For a d-dimensional Wilson coefficient, the initial value defined at the starting energy scale is an array of length d. 

For the Yukawa and gauge couplings, since there can be multiple new physics terms at different energy scales, the initial values must be provided at every energy scale. Therefore, at every energy scale, we need to define a list of (N+1) `yu` values, (N+1) `yd` values, (J+1) `g1` values, (K+1) `g2` values, and (L+1) `g3` values.

If at a new energy scale, the coupling that was runnning from previous energy scale needs to be used, then the initial value of that coupling at the new energy scale should be the final value of that coupling at the previous energy scale. To do this, putting `None` as the initial value of the coupling at the new energy scale will automatically take the final value of that coupling at the previous energy scale.

For example, given `E_TRANS` and `NJKL_val` as defined in the example of  previous section, the initial values of the couplings can be defined as follows:

```python

# initial couplings at the Region 1
# (N, J, K, L) = (0, 0, 0, 0)
initial_couplings_1 = [
   [12.38e-6], # yu
   [26.9e-6],  # yd
   [0.357],    # g1
   [0.651],    # g2
   [1.215],    # g3
]

# initial couplings at the Region 2
# (N, J, K, L) = (1, 1, 0, 1)
initial_couplings_2 = [
   [None, 0.1],
   [None, 0.001],
   [None, 0.1],
   [None],
   [None, 1.1]
]

# initial couplings at the Region 3
# (N, J, K, L) = (1, 0, 1, 2)
initial_couplings_3 = [
   [None, None],
   [None, None],
   [None],
   [None, 0.2],
   [None, 0.3, 0.4]
]

# initial couplings at the Region 4
# (N, J, K, L) = (1, 2, 1, 1)
initial_couplings_4 = [
   [None, None],
   [None, None],
   [None, 0.3, 0.01],
   [None, None],
   [None, None]
]

# combine all initial couplings into a list
initial_couplings = [
   initial_couplings_1,
   initial_couplings_2,
   initial_couplings_3,
   initial_couplings_4
]

# initial values of 9 wilson coefficients at the starting energy scale
initial_wilson_coefficients = [1.0]*9
```

## Gamma Matrix Function
The evolution of the Wilson coefficients depends on the Yukawa and gauge couplings, through the gamma matrix. This matrix is defined as a function that takes the current values of the couplings and returns the gamma matrix for the Wilson coefficients at that energy scale.

In the `n-n_bar-oscillation/wc_evol_and_lambda.ipynb` notebook, we have defined this function as `gamma_matrix_fn()`. 

```python
gamma_matrix_fn(t, yu, yd, g1, g2, g3, NJKL, **kwargs)
```

This function takes as an input the current energy in log scale `t`, the Yukawa couplings `yu` and `yd`, the gauge couplings `g1`, `g2`, and `g3`, and the NJKL values. It returns the gamma matrix for the Wilson coefficients at that energy scale. 

Users can modify this function to define their own gamma matrix, and any additional parameters required by the gamma matrix function can be passed through the `wc_de_kwargs` dictionary in the [`evolve()`](Evolution-Function.md#evolve)` function.

Once everything is set up, you can pass these parameters to the [`evolve()`](Evolution-Function.md#evolve) function in `bnv_running/bnv_running.py`.

```python
t_solutions, y_solutions, sol_info = evolve(E_transitions, NJKL_val, initial_couplings, initial_wc, E_END, gamma_matrix_fn)

```

The structure of the output is defined in [`evolve()`](Evolution-Function.md#evolve).



➡️ Next: 
- [Differential Equations](Differential-Equations.md)
- [Evolution Function](Evolution-Function.md)

