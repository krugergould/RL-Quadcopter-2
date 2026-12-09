# RL-Quadcopter-2

Udacity Deep Reinforcement Learning Nanodegree starter project: teach a simulated quadcopter to fly.

**Honest status:** this is course starter code, and the work is **not finished**. The notebook's "Train your agent" and "Plot the rewards" cells are still `## TODO` placeholders, and the `agents/` package the notebook imports (`agents.policy_search`) is not in this repository, so the notebook will not run to the end. Treat it as an unfinished course project.

## What is here

| File | Purpose |
| --- | --- |
| `Quadcopter_Project.ipynb` | Project notebook (Udacity template, mostly unmodified) |
| `physics_sim.py` | Quadcopter physics simulator (provided by the course) |
| `task.py` | Sample hover-style task and reward definition |
| `data.txt` | Sample simulation output |
| `requirements.txt` | Pinned Python packages (old: `matplotlib==2.0.0`, `numpy==1.14.1`, `pandas==0.19.2`) |

## How to run (original course setup)

The pinned versions are from 2018 and need an old Python (the course used 3.6).

```
conda create -n quadcop python=3.6 matplotlib numpy pandas
source activate quadcop
python -m ipykernel install --user --name quadcop --display-name "quadcop"
jupyter notebook Quadcopter_Project.ipynb
```

Not verified: I did not execute the notebook.

## Credit

Project template and simulator by Udacity (<https://github.com/udacity/RL-Quadcopter-2>). No license file is included here, so the template's original terms apply.
