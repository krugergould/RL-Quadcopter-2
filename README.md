# Deep RL Quadcopter Controller

*Teach a Quadcopter How to Fly!*

A deep reinforcement learning project from a Udacity Nanodegree: a small quadcopter physics simulator, a reward-based task, and a notebook where an agent learns to control the four rotor speeds.

In this project, you will design an agent to fly a quadcopter, and then train it using a reinforcement learning algorithm of your choice! 

## Status

- Works: the simulator (`physics_sim.py`), the task and its reward (`task.py`), and the notebook's sample random agent, whose run is logged in `data.txt`.
- Not done yet: the `agents/` folder is not in this repo, so the notebook's policy-search cell (`from agents.policy_search import PolicySearch_Agent`) fails to import, and the training, reward plot and reflection cells are still empty.
- There are no automated tests.

## What's in the repo

```
physics_sim.py            quadcopter physics: gravity, drag, rotor thrust, 50 steps per second
task.py                   the environment: states, and a reward of 1 - 0.3 x distance from the target
Quadcopter_Project.ipynb  sample agent, plots of position, velocity, angles and rotor speeds, training setup
data.txt                  logged output of the sample run
requirements.txt          pinned versions from the course (2018)
docs/index.html           landing page
```

Landing page: [docs/index.html](docs/index.html) (a single static file).

## Project Instructions

1. Clone the repository and navigate to the downloaded folder.

```
git clone https://github.com/krugergould/RL-Quadcopter-2.git
cd RL-Quadcopter-2
```

2. Create and activate a new environment.

```
conda create -n quadcop python=3.6 matplotlib numpy pandas
source activate quadcop
```

3. Create an [IPython kernel](http://ipython.readthedocs.io/en/stable/install/kernel_install.html) for the `quadcop` environment. 
```
python -m ipykernel install --user --name quadcop --display-name "quadcop"
```

4. Open the notebook.
```
jupyter notebook Quadcopter_Project.ipynb
```

5. Before running code, change the kernel to match the `quadcop` environment by using the drop-down menu (**Kernel > Change kernel > quadcop**). Then, follow the instructions in the notebook.

6. You will likely need to install more pip packages to complete this project.  Please curate the list of packages needed to run your project in the `requirements.txt` file in the repository.