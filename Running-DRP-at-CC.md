Everything is located at CC, so that the management of tasks is done via the web interface, and not via the command line interface available at SLAC (though nothing prevents it, and the command lines discussed in https://github.com/LSSTDESC/ImageProcessingPipelines/wiki/Running-DRP-at-NERSC can be used in a straightforward way)

In this wiki we reuse the nomenclature presented in https://github.com/LSSTDESC/ImageProcessingPipelines/wiki/DESC-DC2-Run2.1i-Preparation-Notes-%E2%80%94-DRAFT whenever possible.

# Software directory
This is located under `/pbs/throng/lsst/software/desc/DC2/$RUNID/$SETUP_TAG` where the two environment variables are defined in the task XML file. In order to change them, one needs to upload a new XML file to SRS (`pipeline load <xml file> at slac` or `Admin->Load XML` on the web interface).

Currently one one need to install 
- ImageProcessingPipelines (we are still pretty bad at versioning it, and we work off `dc2/run2.1` branch)
- meas_extensions_ngmix and  ngmix  for metacalibration
- obs_lsst (we are working on the `dc2/run2.1` branch, with current tag `w.2019.19-run2.1-v1`)  
- pyarrow_conda (until included in the lsst DM conda)
- gcr-catalogs,  generic-catalog-reader, DC2-production for DPDD catalog and parquet file creation


# Production directory
This is `IN2P3_DATAPRODUCTS`, typically `/sps/lsst/dataproducts/desc/DC2/<prod major identifier>/<stack version identifier>` where `<prod major identifier>=Run2.1i` and `<stack version identifier>=w_2019_19-v1` for instance

- create the $IN2P3_DATAPRODUCTS directory, and copy over all the neeeded structure : `ref_cats`, `calibrations` and `CALIB` directories, and the `_mapper` file.
- Create or copy/modify a `stream_config.sh` that will configure the particulars of the task to launch. It references a `checkpoints.sh` type of file that will define which parts of the tasks are to be run or skipped over, or be considered as stoppers. This `checkpoints.sh` also need to be created or copied/modified over.
- Go to the DESC SRS Admin page, and under "CREATE STREAM" choose the task to be run in the menu, set the stream number (typically -1 to increament automatically) and enter in the Args box the line `LOCAL_CONFIG="<path to the stream_config.sh script> arg1 arg2..."` where arg1 arg2 are optional shell script arguments. *Mind the double quotes!*

# Structure of the stream_config script
[TO DO]

# Some monitoring tools at CC
- SPS storage: https://ccspsmon.in2p3.fr/fi/?s=lsst&t=weekly&m=sfre ou plus généralement https://ccspsmon.in2p3.fr/fi/?s=lsst
- global monitoring (restricted): https://mon.lsst.eu
- Batch jobs allocated/used : https://cctools.in2p3.fr/mrtguser/mrtguser/lsst/sge_objectives_lsst.html
- CVMFS repository browser : http://cernvm-monitor.cern.ch/cvmfs-monitor/cb/browser/sw.lsst.eu/latest//linux-x86_64/lsst_distrib