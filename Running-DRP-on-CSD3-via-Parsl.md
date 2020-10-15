This page describes my experiences of running the new DRP Parsl workflow on the CSD3 system at Cambridge in the UK. CSD3 is a fairly standard HPC system with backend nodes accessed through the Slurm batch system, and filesystems shared between frontend and backend, so this may be useful for running the workflow on other similar systems.

## Installing Parsl

To install Parsl, I set up and activated a Miniconda 3 environment, and then ran:

`pip install 'parsl[monitoring] @ git+https://github.com/parsl/parsl@lsst-dm-202005'`

to install Parsl and its dependencies.

## Obtaining the LSST pipeline software

CSD3 uses Singularity as its container runtime, so I retrieved a suitable container image from DockerHub and converted it to Singularity's sandbox format:

`singularity pull docker://lsstdesc/desc-drp-stack:v19-dc2-run2.2-v4`

`singularity build --sandbox sandbox-v4/ desc-drp-stack_v19-dc2-run2.2-v4.sif`

Because the ImageProcessingPipelines workflow is set up to use Shifter, it was necessary to create a Singularity wrapper and modify the workflow to use it instead of the Shifter version. I added a `wrap_singularity_container` function along with the existing `wrap_shifter_container` in `workflowutils.py`, and edited the code to call the Singularity version. The function is very similar to the original Shifter version, but the final line is of the form:

`return "echo $(date) wrap-shifter: about to start singularity; singularity exec -B {workflow_src_dir}:/opt/parsl <directory_containing_container_image> /opt/parsl/container-inner.sh {cwd} {cmd}".format(workflow_src_dir = workflow_src_dir, cmd=cmdfile, cwd=os.getcwd())`

It was also necessary to create a new configuration for the workflow, containing the correct parameters for submitting to the CSD3 batch system, the correct location for the data repository and input data, etc. This step is quite system-specific but mostly involves modifying Slurm parameters and filesystem paths.

For the workflow itself, we used this branch: [https://github.com/LSSTDESC/ImageProcessingPipelines/tree/benc-jamesp-multiband-filter-select](https://github.com/LSSTDESC/ImageProcessingPipelines/tree/benc-jamesp-multiband-filter-select).

## Repository and input data

A data repository was created, containing calibrations, reference catalogs and brighter-fatter kernels copied from Cori, as well as an appropriate `_mapper` file. Input data was a subset of data from Run2.2i.

It was then possible to run the workflow:

`python workflow.py csd3-configuration.py`

## Problems encountered

### MPI errors

Initially, MPI errors were causing several tasks within the workflow to fail. This was due to a mismatch between the version of MPI within the container and the version installed on the system itself. However, MPI was not actually necessary for the workflow; the high level driver scripts within the LSST pipeline automatically use MPI to create a process pool, but within the workflow the intention is for all of the parallelism to happen at the Parsl level rather than lower down. To solve this problem, as well as allowing for finer grained tasks, the workflow was rewritten to remove the usage of the high level driver scripts and instead directly invoke their lower level components.

### Excessive CPU utilisation on frontend

On a few occasions the workflow was terminated by CSD3's watchdog process because it used too much CPU time on the frontend nodes. This was due to the Parsl monitoring code. It was possible to run the workflow to completion by disabling the monitoring (removing the line that constructs the `MonitoringHub` object in the code), at the expense of not having access to the monitoring information. Future optimization of Parsl may alleviate this issue.

### Minor issues

Some or all of these may have been fixed in the workflow itself by now, but they are documented here for completeness.

* the `filter_in_place` function within `ingest.py` had to be changed to a `@bash_app` instead of a `@python_app`.
* redundant `--batch-type` and `--cores` arguments had to be removed from some commands.
* the `tract2visit` pipeline stage was being passed an empty array of dependencies instead of being passed the futures from the sky correction stage, causing it to sometimes run before its input was ready.
* `tract2visit_mapper` was placing its output in the wrong rerun directory. It should have been putting it in the `metadata` directory.
* a patch was supplied by Ben Clifford to fix a dependency problem in the later (tract) stages of the pipeline.
* some of the `forced_phot_coadd` tasks failed because no input existed for their band. In this case the workflow should be modified to prevent them from running when not required (though in practise because they are at the end of the pipeline this doesn't cause any problems other than spurious errors appearing in the logs).
