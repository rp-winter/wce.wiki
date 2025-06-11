### Welcome to the bnv-running wiki!

This wiki is designed to help you get started with the bnv-running project.


This project numerically solves the coupled differential equations for Wilson coefficients and gauge/Yukawa couplings in the context of effective field theory (EFT) scenarios. It uses Python and `scipy`'s ODE solver to evolve parameters across energy scales.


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

The `evolve()` function in `bnv_running/bnv_running.py` is the main entry point for running the numerical evolution of Wilson coefficients and couplings. It takes initial conditions and evolves them over a specified energy range.

The `bnv_running/differential_equations.py` file contains the of the Differential Equations (DEs) that govern the evolution of the parameters. You can modify these equations to suit your specific EFT scenario.

## 📚 Content