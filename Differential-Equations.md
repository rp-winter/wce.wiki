# Differential Equations for BNV Running

The evolution of Baryon Number Violating (BNV) Wilson coefficients and gauge/Yukawa couplings is governed by a set of differential equations. The evolution of the wilson coefficients is coupled to the evolution of the yukawa couplings ($y_{un}$ and $y_{dn}$) and the gauge couplings ($g_{1j}$, $g_{2k}$, $g_{3l}$). The equations are defined in the `bnv_running/differential_equations.py` file. 

`couplings_de()` defines the differential equations for the gauge and Yukawa couplings, while `wc_de()` defines the differential equations for the Wilson coefficients. These functions can be changed by the user as per their requirements. Here, we provide a brief overview of the functions and their parameters.

## `couplings_de()`
The `couplings_de()` function defines the differential equations for the gauge and Yukawa couplings. It takes the following parameters:  
#### Input Parameters:
- `yu`: List of values of $y_{un}$ at a given energy scale.
- `yd`: List of values of $y_{dn}$ at a given energy scale.
- `g1`: List of values of $g_{1j}$ at a given energy scale.
- `g2`: List of values of $g_{2k}$ at a given energy scale.
- `g3`: List of values of $g_{3l}$ at a given energy scale.
- `NJKL`: A list of integers [N, J, K, L] that determines the number of new physics terms in the Yukawa and gauge couplings.

The function returns a list of the derivatives of the Yukawa and gauge couplings with respect to the logarithm of the energy scale $t = \ln(\mu)$.

#### Output:
A list that contains:
- First $(N+1)$ terms for the derivatives of the Yukawa couplings $y_{un}$.
- Next $(N+1)$ terms for the derivatives of the Yukawa couplings $y_{dn}$.
- Next $(J+1)$ terms for the derivatives of the gauge coupling $g_{1j}$.
- Next $(K+1)$ terms for the derivatives of the gauge coupling $g_{2k}$.
- Last $(L+1)$ terms for the derivatives of the gauge coupling $g_{3l}$.

## `wc_de()`
The `wc_de()` function defines the differential equations for the Wilson coefficients.  
The derivative of the Wilson coefficients is coupled to the Yukawa and gauge couplings through the gamma matrix. The gamma matrix is a user defined function that takes the input parameters and returns the gamma matrix for the Wilson coefficients at the given energy scale.
It takes the following parameters:
#### Input Parameters:
- `t`: The logarithm of the energy scale, $t = \ln(\mu)$.
- `wc`: List of values of Wilson coefficients at the given $t$.
- `yu`: List of values of $y_{un}$ at the given $t$.
- `yd`: List of values of $y_{dn}$ at the given $t$.
- `g1`: List of values of $g_{1j}$ at the given $t$.
- `g2`: List of values of $g_{2k}$ at the given $t$.
- `g3`: List of values of $g_{3l}$ at the given $t$.
- `NJKL`: A list of integers [N, J, K, L] that determines the number of new physics terms in the Yukawa and gauge couplings.
- `gamma_matrix_fn`: A function that takes input parameters t, yu, yd, g1, g2, g3, NJKL and returns the gamma matrix for the Wilson coefficients at the given $t$. Additional arguments can be passed to this function via `wc_de_kwargs`.
- `wc_de_kwargs`: (Optional) A dictionary of additional keyword arguments to be passed to the `gamma_matrix_fn`.

#### Output:

A list that contains the derivatives of the Wilson coefficients with respect to $t$.

[⬅️ Previous: Home](home.md) | [➡️ Next: Evolution Function](Evolution-Function.md)
