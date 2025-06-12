# Evolution Function
This section explains the functions mentioned in the `bnv_running/bnv_running.py` file, which is the main driver for the numerical evolution of Wilson coefficients and gauge/Yukawa couplings. It uses the `scipy` library's RK45 ODE solver to simultaneously solve the two sets of differential equations [`couplings_de()`](Differential-Equations.md#couplings_de) and [`wc_de()`](Differential-Equations.md#wc_de) defined in the `bnv_running/differential_equations.py` file.

A state vector is defined as a concatenation of all the Yukawa couplings, gauge couplings, and Wilson coefficients.

The `seperate_states()` function is used to separate the state vector into its components: Yukawa couplings, gauge couplings, and Wilson coefficients.

The `combined_odes()` is a wrapper function that combines the two sets of differential equations, the gauge/Yukawa couplings and the Wilson coefficients, into a single function that can be passed to the ODE solver. It takes the state vector and all the other parameters of `couplings_de()` and `wc_de()` as arguments, uses `seperate_states()` to extract couplings and wilson coefficients, and then pass them on to the respective differential equations.

The [`evolve()`](Evolution-Function.md#evolve) function evolves the Wilson coefficients and couplings over a specified energy range, starting from given initial conditions. This function is the main entry point for running the numerical evolution.

## `evolve()`
Check [Documentation](Home.md#documentation) to better understand the parameters of this function.

### Input Parameters:
- `E_TRANSITION`: The energy scale at which new physics is introduced. _(The first element is the starting energy scale from which the evolution starts)_
- `NJKL_val`: A list of integers [N, J, K, L] that determines the number of new physics terms in the Yukawa and gauge couplings. _Check [here](Home.md#how-to-define-new-couplings-at-different-energy-scales) for more details._
- `initial_couplings`: A list of arrays containing the initial values of the Yukawa couplings and gauge couplings at each `E_TRANSITION`. _Check [here](Home.md#how-to-define-the-initial-values) for more details_.
- `initial_wc`: An array containing the initial values of the Wilson coefficients at the starting energy scale.
- `E_END`: The final energy scale to which the evolution is performed.
- `gamma_matrix_fn`: A function that takes input parameters and returns the gamma matrix for the Wilson coefficients at the given energy scale. Additional arguments can be passed to this function via `evolve_kwargs`. _Check [Gamma Matrix Function](Home.md#gamma-matrix-function) for more details._
- `grid_points`: _[Default=500]_ The number of grid points to use for the evolution. If `int`, it takes constant number of grid points at every region of the energy scale. If `list`, it takes the number of grid points for each region of the energy scale.
- `wc_de_kwargs`: _[Default=None]_ A dictionary of additional keyword arguments to be passed to the `wc_de()` function or the `gamma_matrix_fn()` function.

### Output:
The `evolve()` function returns a tuple containing:
- `t_solutions`:
A list corresponding to each region of the energy scale, containing an array of logarithm of the energy scales at which the solutions are computed.
- `y_solutions`: A list corresponding to each region of the energy scale, containing a dictionary with keys:
   - `'yu'`: A list of length (N+1) corresponding to the given energy region, containing the evolved Yukawa couplings at energy scales described by `t_solutions`.
   - `'yd'`: A list of length (N+1) corresponding to the given energy region, containing the evolved Yukawa couplings at energy scales described by `t_solutions`.
   - `'g1'`: A list of length (J+1) corresponding to the given energy region, containing the evolved gauge couplings at energy scales described by `t_solutions`.
   - `'g2'`: A list of length (K+1) corresponding to the given energy region, containing the evolved gauge couplings at energy scales described by `t_solutions`.
   - `'g3'`: A list of length (L+1) corresponding to the given energy region, containing the evolved gauge couplings at energy scales described by `t_solutions`.
- `sol_info`: A dictionary containing information about the ODE solver, with keys:
        - `status`: The status of the ODE solver.
        - `success`: A boolean indicating whether the ODE solver was successful.
        - `message`: A message from the ODE solver.


⬅️ Previous:
- [Differential Equations](Differential-Equations.md) 
- [Home](home.md)
