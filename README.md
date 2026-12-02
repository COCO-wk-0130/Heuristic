# Heuristic Algorithms

A small Python experiment with a genetic algorithm. The current notebook minimizes the distance between a candidate and a fixed three-dimensional target. The repository also contains a separate generator for example item weights and values; the notebook’s current objective is not a knapsack solver.

## Run the notebook

```shell
python -m venv .venv
# Activate .venv for your shell, then:
python -m pip install -r requirements.txt
```

In PowerShell, activate with `.\.venv\Scripts\Activate.ps1`; on macOS or Linux, use `source .venv/bin/activate`.

Run `cd GA`, then `python -m notebook`, and open [GA.ipynb](GA/GA.ipynb). Starting in `GA/` keeps the local `Data_Generate.py` module on the notebook’s import path.

- [GA.ipynb](GA/GA.ipynb): Genetic algorithm and plots.
- [Data_Generate.py](GA/Data_Generate.py): Example item weights and values.
