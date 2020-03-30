# Setting up a Repo

This document assumes you are working with imSim simulated data.

Under your top-level directory for your DM repo, you will need the following necessary components for DM processing:

* __mapper_ which describes the type of data being processed, i.e. ImSim data
    * _mapper is a simple text file containing: `lsst.obs.lsst.imsim.ImsimMapper`
* _CALIB_ ingested calibration data including biases, flats, darks, sky images
* _calibration_ Brighter Fatter kernels which is a type of calibration but stored in a separate directory
* _ref_cats_ ingested reference catalog 

Ingested CALIB, reference catalogs, as well as the Brighter Fatter Kernels can be found under `/global/projecta/projectdirs/lsst/production/DC2_ImSim`. A description of the precise [CALIB, ref_cats, and calibrations used for Run2.2i](https://confluence.slac.stanford.edu/display/LSSTDESC/DESC+DRP+DC2+Run2.2i+Processing) is on Confluence.

If using the ingested CALIB tarball, note that after unpacking the CALIB tarball, you will need to run `cd CALIB; python symlink_flats.py` to create the necessary symlinks for the flats across all bands.

A tarball containing a DESC DM Gen2 Repo, without any ingested data, is available for download from HPSS and is accessible via [Globus](https://www.globus.org/) under: `/home/projects/desc/DM/desc_dm_gen2_emptyrepo.tar`
[Instructions for accessing NERSC HPSS using Globus](https://confluence.slac.stanford.edu/display/LSSTDESC/NERSC+HPSS)

An empty DESC DM Gen2 repo is available at NERSC: `/global/cscratch1/sd/descdm/desc_dm_gen2_emptyrepo`