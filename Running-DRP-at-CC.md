Everything is located at CC, so that the management of tasks is done via the web interface, and not via the command line interface available at SLAC (though nothing prevents it, and the command lines discussed in https://github.com/LSSTDESC/ImageProcessingPipelines/wiki/Running-DRP-at-NERSC can be used in a straightforward way)

In this wiki we reuse the nomenclature presented in https://github.com/LSSTDESC/ImageProcessingPipelines/wiki/DESC-DC2-Run2.1i-Preparation-Notes-%E2%80%94-DRAFT whenever possible.

# Software directory
This is located under `/pbs/throng/lsst/software/desc/DC2/$RUNID/$SETUP_TAG` where the two environment variables are defined in the task XML file. In order to change them, one needs to upload a new XML file to SRS (`pipeline load <xml file> at slac` or `Admin->Load XML` on the web interface)

# Production directory
This is `IN2P3_DATAPRODUCTS`, typically `/sps/lsst/dataproducts/desc/DC2/<prod major identifier>/<stack version identifier>` where `<prod major identifier>=Run2.1i` and `<stack version identifier>=w_2019_19-v1` for instance
