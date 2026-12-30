# MarvinOS Compute

MarvinOS Compute gives people and coding agents a prepared Python environment for running their own analysis on the GPU. It handles installation, version pinning, and sharing the GPU with the rest of MarvinOS.

Status: planning and early development. This is not a released part of MarvinOS.

## What it should do

- **Provide a pinned environment.** Install a tested set of GPU libraries in a private environment, with a lock file so every machine gets the same versions.
- **Run a script safely.** `marvinos-compute run script.py` takes the shared GPU lease, runs the script, and always releases the lease afterward. Support a time limit and cancellation.
- **Offer an optional sandbox.** Run untrusted or agent-written scripts with access limited to one working folder, the GPU, and no network.
- **Check the installation.** A self-test runs a small job with each library and reports versions, GPU, and free memory.
- **Include examples.** Short, runnable examples for array math, data analysis, clustering, and Bayesian inference.
- **Install in parts.** The full set is large, so let people install only the groups they need.
- **Stay independent.** Other MarvinOS repos must be able to work without this one installed.

## Software

- [CuPy](https://github.com/cupy/cupy) (MIT) for NumPy-style arrays on the GPU.
- [cuDF](https://github.com/NVIDIA/cudf) and [cuML](https://github.com/NVIDIA/cuml) (Apache 2.0) for data frames and machine learning.
- [JAX](https://github.com/jax-ml/jax) and [NumPyro](https://github.com/pyro-ppl/numpyro) (Apache 2.0) for numerical computing and Bayesian statistics.
- bubblewrap for sandboxing.

Pick CUDA builds that work together. If two libraries conflict, give them separate environments.

## First milestone

A setup script, a runner that manages the GPU lease and cleans up on every exit path, a self-test, and one example per library.

## Later

- A notebook-style or GNOME interface that does not open a TCP port.
- A controlled way for MarvinOS Coder sessions to submit GPU jobs.

## Expected needs from other repositories

- MarvinOS-Coder: an opt-in way to submit jobs from its sandbox. Its code is currently not allowed to take the GPU lease.
- MarvinOS-AIFS: a low-priority GPU lease for long jobs and a way to free GPU memory.

## Working boundaries

- Work only on files inside this repository, `MarvinOS-Compute`, and only on its `future` branch.
- Do not create, switch to, merge into, or push to any other branch.
- You may read other MarvinOS repositories to learn their interfaces. Do not edit, build, test, or commit in them. This includes their `AGENTS.md` files, so the note-passing habit used by older MarvinOS repositories does not apply here.
- If you need a change in another repository or another branch, tell the project owner. Say which repository, what change is needed, and why. Do not make the change yourself.

See [AGENTS.md](AGENTS.md) for the full development rules.

## License

MarvinOS-authored code is licensed under AGPLv3. See [LICENSE](LICENSE) and [AS-IS.txt](AS-IS.txt). Third-party software, models, and data keep their own licenses.
