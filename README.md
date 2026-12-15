# BonnStAndrews2026
Data for Bonn - StAndrews "PopGen AI Beyond Classification" workshop

## Setup

1. Create and activate the environment:
   ```
   conda env create -f environment.yml
   conda activate deepblues_ws
   ```
2. Register the Jupyter kernel:
   ```
   python -m ipykernel install --user --name=deepblues_ws --display-name "Python (deepblues)"
   ```
3. Unzip the data in this folder:
   ```
   unzip sumstats.zip
   unzip constant_parameters_10k_sim.zip
   ```
4. Start Jupyter (`jupyter lab`) and select the **Python (deepblues)** kernel.

## Notebooks

Run them in this order:

1. `Workshop_DeepBlues_Classification.ipynb` classifies simulations as neutral or under balancing selection at HLA-A and HLA-DOA. It uses unzipped `sumstats/`.
2. `Workshop_DeepBLUES_ParameterEstimation.ipynb` estimates the parameters β and B from summary statistics. It uses unzipped `constant_parameters_10k_sim/`.

Working through both notebooks took about 1.5 hours in a journal club session.

## Bonus

`PopGenSuSt_Train_DeepBLUES_4models.ipynb` classifies four scenarios (neutral, balancing selection, linkage disequilibrium, and balancing selection with linkage disequilibrium) in a simpler simulation with four populations and no demography. Unzip `popgen_sumstats.zip` in this folder before running it.
