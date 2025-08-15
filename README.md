# griffiths-electrodynamics-5e-python
Python port for the computer exercises in Griffiths' *Introduction to Electrodynamics*, 5th ed. (WIP)

- (c) Ted Corcovilos, 2025, [corcovilost@duq.edu](mailto:corcovilost@duq.edu)

The computational exercises in David J. Griffiths' *Introduction to Electrodynamics,* 5th ed. (Cambridge, 2023, ISBN: 9781009397759) ([link to publisher's website](https://www.cambridge.org/highereducation/lti/FD23E188E2BDCDB40199CFE3386EC08F))
are written in *Mathematica*.  This repo contains ports of this code to `python` in Jupyter notebook format.  Note that this repo *does not contain solutions*,
only ports of the (possibly incomplete) code from the book or the publisher's website.

This is an ongoing project.  Materials will be added gradually as I work through the textbook while teaching the corresponding courses
([Duquesne University's](https://www.duq.edu) PHYS470 and PHYS473) during Fall 2025 and Spring 2026.

## python environment
The python environment for this repo uses `conda`.  The package specifications are located in the `environment.yml` file.

### Initial setup
To set up the `conda` environment
run the following commands from the terminal (e.g. bash or PowerShell), from the repo's folder, to create a conda environment called `electrodynamics`, activate that environment, and install the juptyer kernel.

Run this code *once* after cloning the repo to initialize the conda environment:

```{bash}
conda env create -f environment.yml -n electrodynamics
conda activate electrodynamics
python -m ipykernel install --user --name electrodynamics --display-name "Python (electrodynamics)"
conda deactivate
```

### Usage
If you're running the Jupyter notebooks inside Juptyer or Jupyterlab, the kernel should automatically be selected when you open the file.
