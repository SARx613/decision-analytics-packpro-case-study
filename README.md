# PackPro: Planning Wholesale Locations

Team project for **Decision Analytics in the AI Era** (2026/27).
Case study: *Planning Wholesale Locations for PackPro*.

## Problem
PackPro plans to open cash-and-carry stores in the fictitious city of Rivemont.
Choose which of 12 candidate sites to open, with which format (small or large),
and which of 150 potential clients to serve, to maximise the captured weekly
demand under a EUR 1,100,000 budget and per-store capacity limits.

## Approach
- **Stage 1**: regression to predict `weekly_demand` from client features and
  distance, then a mixed-integer linear program (Gurobi) for site, format and
  assignment decisions. Negative predictions are clipped to zero.
- **Stage 2**: compare loyal and non-loyal clients, train a loyalty classifier
  and one demand regression per group, re-solve the MILP, then evaluate the
  Stage 1 solution with the Stage 2 demand estimates.

## Repository layout
| Path | Content |
|---|---|
| `PackPro_Datasets/` | Historical clients, potential clients, candidate sites (Excel) |
| `Packpro_Project.ipynb` | Analysis notebook (data loading, Stage 1, Stage 2) |

## Setup
```bash
pip install gurobipy pandas openpyxl scikit-learn matplotlib jupyter
```
The restricted Gurobi licence is enough (1,824 variables, below the 2,000 limit).
