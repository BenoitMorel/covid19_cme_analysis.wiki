# Developpers guide

## Git repository

The main elements in the git repository are:
* The installation script `setup.sh`: automatically clones and installs all the dependencies
* The `scripts` directory: contains all helpers used in the pipeline. Most general ones are `common.py` `util.py`. The scripts typically call the different software (raxml-ng, epa-ng etc.) and manipulate their inputs and outputs.
* The `pipeline` directory: contains each step of the pipeline. A step is a short python executable that calls
helpers from the `scripts` directory.

## Working directory

The working directory contains all the data, runs and results of the pipeline. This directory is NOT versioned with git. The pipeline automatically creates the working directory (under `GIT_REPO_ROOT/work_dir`)

