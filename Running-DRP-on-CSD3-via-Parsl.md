# Running DRP on CSD3 via Parsl

This page describes my experiences of running the new DRP Parsl workflow on the CSD3 system at Cambridge in the UK. CSD3 is a fairly standard HPC system with backend nodes accessed through the Slurm batch system, and filesystems shared between frontend and backend, so this may be useful for running the workflow on other similar systems.

## Installing Parsl

To install Parsl, I set up and activated a Miniconda 3 environment, and then ran:

`pip install 'parsl[monitoring] @ git+https://github.com/parsl/parsl@lsst-dm-202005'`

to install Parsl and its dependencies.

## Obtaining the LSST pipeline software

CSD3 uses Singularity as its container runtime, so I retrieved a suitable container image from DockerHub and converted it to a suitable format for Singularity:

`singularity pull docker://lsstdesc/desc-drp-stack:v19-dc2-run2.2-v4`

`singularity build --sandbox sandbox-v4/ desc-drp-stack_v19-dc2-run2.2-v4.sif`
