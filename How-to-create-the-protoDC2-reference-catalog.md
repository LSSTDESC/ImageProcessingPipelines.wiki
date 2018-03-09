This page describes how the protoDC2 reference catalog has been generated at CC-IN2P3. The goal is to keep memory of what has been done, it is not intended to be a production quality set of instructions.

The main code from Scott Daniel is in https://github.com/LSSTDESC/sims_GCRCatSimInterface/tree/u/danielsf/refCat (master branch)

### pre-requisite
* Twinkles - DC2-Run1.1-v4
* OM10 - 0.8
* LensPop
* GCRCatalogs - 0.6.14

### Extra python utility packages
* corner

### Build recipe
* working directory : `/sps/lsst/users/lsstprod/desc/DC2-test`
* get a local copy of /global/projecta/projectdirs/lsst/groups/SSim/DC2/agn_db_mbh_7.0_m_i_30.0.sqlite from NERSC

As `generate_dc2_reference_catalog.py` is using SED libraries, we need to setup a writable directory to store the SED cache

    mkdir sed_library
    ln -s /sps/lsst/software/lsst_sims/sims_2_5_0/stack/current/Linux64/sims_sed_library/2017.01.24/agnSED
    ln -s /sps/lsst/software/lsst_sims/sims_2_5_0/stack/current/Linux64/sims_sed_library/2017.01.24/flatSED
    ln -s /sps/lsst/software/lsst_sims/sims_2_5_0/stack/current/Linux64/sims_sed_library/2017.01.24/mflare/
    ln -s /sps/lsst/software/lsst_sims/sims_2_5_0/stack/current/Linux64/sims_sed_library/2017.01.24/rrly_lc/
    ln -s /sps/lsst/software/lsst_sims/sims_2_5_0/stack/current/Linux64/sims_sed_library/2017.01.24/cepheid_lc/
    ln -s /sps/lsst/software/lsst_sims/sims_2_5_0/stack/current/Linux64/sims_sed_library/2017.01.24/galaxySED/
    ln -s /sps/lsst/software/lsst_sims/sims_2_5_0/stack/current/Linux64/sims_sed_library/2017.01.24/microlens/
    ln -s /sps/lsst/software/lsst_sims/sims_2_5_0/stack/current/Linux64/sims_sed_library/2017.01.24/ssmSED/
    ln -s /sps/lsst/software/lsst_sims/sims_2_5_0/stack/current/Linux64/sims_sed_library/2017.01.24/eb_lc/
    ln -s /sps/lsst/software/lsst_sims/sims_2_5_0/stack/current/Linux64/sims_sed_library/2017.01.24/igm
    ln -s /sps/lsst/software/lsst_sims/sims_2_5_0/stack/current/Linux64/sims_sed_library/2017.01.24/starSED/

    source /sps/lsst/software/lsst_sims/sims_2_5_0/loadLSST.bash
    setup lsst_sims
    setup sims_GCRCatSimInterface -t lsstprod
    export PYTHONPATH=/sps/lsst/users/lsstprod/desc/DC2-test/local-python/lib/python3.6/site-packages:$PYTHONPATH
    export PYTHONPATH=/pbs/throng/lsst/software/desc/packages/gcr-catalogs:$PYTHONPATH
    SIMS_SED_LIBRARY_DIR=/sps/lsst/users/lsstprod/desc/DC2-test/sed_library
    python my_packages/sims_GCRCatSimInterface/bin.src/generate_dc2_reference_catalog.py --agn_db agn_db_mbh_7.0_m_i_30.0.sqlite

