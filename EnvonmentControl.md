# Environment Control

This page tell you how to config develop environment.

## Install miniconda

Visit [here](https://conda.io/en/latest/miniconda.html) and select the package according to your computer. And follow the steps [here](https://conda.io/projects/conda/en/latest/user-guide/install/index.html).

## Install requirments

We use `conda` as the environment and we offer a package list `environment.txt`.

```bash
cd path/to/this/projet/
conda create --file=environment.txt
```

## Activate the environment

```bash
conda activate thedarkroom
```

After executing this command, you will see the environment name ahead the terminal command line.

For example:

```bash
(thedarkroom) pancongwen@machine:~/thedarkroom
```