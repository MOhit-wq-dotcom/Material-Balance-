# Material Balance Project

A material balance analysis tool for a gas cap drive reservoir, using the **Havlena and Odeh (1963)** form of the material balance equation. The notebook uses production and PVT data to history-match the reservoir and estimate key volumetric parameters.

## What it does

- Loads production and PVT data (pressure, Np, Rp, Bo, Rs, Bg) for a gas cap drive reservoir
- Visualizes how Rp, Rs, Bo, and Bg vary with reservoir pressure
- Computes the material balance terms **F**, **Eo**, and **Eg** using the Havlena-Odeh equation
- Performs a linear regression of **F/Eo** vs **Eg/Eo** to history-match the reservoir
- Estimates:
  - **N** — Initial Oil in Place (MMSTB)
  - **m** — Gas Cap Ratio
  - **G** — Initial Gas Cap Volume (Bscf)

## Requirements

- numpy
- pandas
- matplotlib
- seaborn

Install with:

```bash
pip install numpy pandas matplotlib seaborn
```

## Usage

Open `Material_balance_project.ipynb` and run all cells. Replace the production/PVT data with your own reservoir data to analyze a different field.

## Output

The notebook prints the estimated initial oil in place, gas cap ratio, and initial gas cap volume, along with plots showing PVT trends and the history match regression.
