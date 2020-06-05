# Developpers guide

## Git repository

The main elements in the git repository are:
* The installation script `setup.sh`: automatically clones and installs all the dependencies
* The `scripts` directory: contains all helpers used in the pipeline. Most general ones are `common.py` `util.py`. The scripts typically call the different software (raxml-ng, epa-ng etc.) and manipulate their inputs and outputs.
* The `pipeline` directory: contains each step of the pipeline. A step is a short python executable that calls helpers from the `scripts` directory. 

## Working directory

The **working directory** contains all the data, runs and results of the pipeline. This directory is NOT versioned with git. The pipeline automatically creates the working directory (under `GIT_REPO_ROOT/work_dir`)

A **dataset** is a snapshot of the available sequences. A dataset directory name contains the date of the snapshot and an index (in case we do several snapshots the same day). For instance: `GIT_REPO_ROOT/work_dir/2020-05-05_00`.

A **version** corresponds to one alignment generated from a dataset. The different types of alignments are described in the paper. For instance: `GIT_REPO_ROOT/work_dir/2020-05-05_00/FMSAO`.

The `Paths` class defined in `scripts/common.py` contains the paths of all important input and output files of the pipeline, given a dataset and version.
For instance, to access the set of plausible trees of the 5th May snapshot and generated from the "full MSA with output" (FMSAO) alignment, one needs to create an instance `paths` of `Paths` with the version `2020-05-05_00` and the dataset `FMSAO`, and then access the file path through the property `paths.raxml_credible_ml_trees`.

## Running a step of the pipeline

Each step of the pipeline (except for the first one, I'll let Pierre explain how this one works) is a python executable that takes as arguments a version and a dataset. For instance: `./pipeline/9_mptp_on_all_trees.py 2020-05-05_00 smsan`

(Unofficial alternative syntax: `./pipeline/9_mptp_on_all_trees.py work_dir/2020-05-05_00/smsan/`

We have pinned in our slack channel a link to a document showing the dependencies between each steps, and the current state of the pipeline.

## Adding a step in the pipeline

Just copy any existing step, and call your own scripts. We might want to refactor the step names if we need more steps, because they are indexed with `1_`, `2_` etc. 

Please keep in mind that we might need to call a step of the pipeline several times with the same parameters (if we want to restart the pipeline)!! Some of the tools we run fail to run if their output directory already exists, so please make sure that your scripts takes care of this!

## Adding a software in the pipeline

Make sure to update the `setup.sh` script to automatically install your tool. Also, add a variable in `scripts/common.py` with the path to your tool executable. 