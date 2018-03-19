The following set of commands are for the CC-IN2P3 environment but it should be easy to port them at NERSC. We suppose that the LSST software is available in `/sps/lsst/software/lsst_distrib` and we run under the `lsstprod` account.

# Setup directory structure

    cd /sps/lsst/data/desc/DC2
    mkdir input output 
    cd /sps/lsst/users/lsstprod/desc/DC2
    ln -s /sps/lsst/data/desc/DC2/input
    ln -s /sps/lsst/data/desc/DC2/output

# Build extra packages

    mkdir my_packages
    cd my_packages
    git clone https://github.com/LSSTDESC/obs_lsstSim
    source /sps/lsst/software/lsst_distrib/w_2018_08/loadLSST.bash
    setup pipe_tasks
    cd obs_lsstSim
    setup -k -r .
    scons
    eups declare -r . -t lsstprod

# Create setup file

    cd /sps/lsst/data/desc/DC2
    cat > setup.sh 
      source /sps/lsst/software/lsst_distrib/w_2018_08/loadLSST.bash
      setup -k obs_lsstSim -t lsstprod
      setup pipe_tasks
      setup pipe_drivers
      setup meas_extensions_psfex
      setup meas_modelfit
      setup meas_extensions_photometryKron
      setup meas_extensions_shapeHSM
    ^D

# Create reference catalog

We assume that we use the ref_cat_Run1.1p.txt reference catalog which needs the configuration file available at: `https://github.com/LSSTDESC/ImageProcessingPipelines/blob/u/jchiang/pegasus_daxgen_files/configs/DC1_IngestRefConfig.py`

    ingestReferenceCatalog.py input ref_cat_Run1.1p.txt --configfile DC1_IngestRefConfig.py

This creates the ref_cats tree in the input directory

# Ingest the visit(s) with `ingestDriver.py`

## Create a list of files to ingest

You can use the following script to create the list of files to ingest

    https://github.com/LSSTDESC/ImageProcessingPipelines/blob/master/python/desc/scripts/createIngestFileList.py

## Ingest the data

The `ingestDriver.py` script is now working well for simulated images, and should be used instead of `ingestSimImages.py` for a more efficient ingest with a large number of files to ingest (requires a `setup pipe_drivers`). It will create two separate folders in the `input` directory (`eimage` and `raw`).

    export OMP_NUM_THREADS=1
    ingestDriver.py input @visits.txt --cores 16

The `visits.txt` file contains the list of files to ingest (their absolute path). Using such a file allows to ingest a large amount of data with a single `ingestDriver.py` command line (several hundred of thousand in a few hours).

## Batch job

Using `ingestDriver.py` in a batch job (at CC-IN2P3) must be done in the `mc_long` or `mc_huge` queues, with the following set of options `-q mc_huge -pe multicores 8` added to the `qsub` command.  

## `ingestSimImages`
The previous way of ingesting the simulated images is to use
 
   ingestSimImages.py input /sps/lsst/datasets/desc/DC2/DC2-phoSim-3_WFD-r/000000/lsst_e*.gz

# Run `processEimage.py`

    processEimage.py input --output output --id visit=162700 raft='4,3' sensor='2,1' --configfile my_packages/obs_lsstSim/config/processEimage.py

# Run `makeFpSummary.py`
    makeFpSummary.py input --id visit=<visit_id> --output output
At the present this code lives in the branch obs_lsstSim:u/krughoff/fp_overview

# Run `validateDrp.py`
[@wmwv says : The simplest command you can run is just:]

    validateDrp.py input

This will dump the files in the current working directory.  The output files will be a JSON file with the metrics and intermediate products, plots for each of the metrics, and the STDOUT will have details on the performance versus the standard KPMs.

