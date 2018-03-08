This page describes how the protoDC2 reference catalog has been generated at CC-IN2P3. The goal is to keep memory of what has been done, it is not intended to be a production quality set of instructions.

The main code from Scott Daniel is in https://github.com/LSSTDESC/sims_GCRCatSimInterface/tree/u/danielsf/refCat

### pre-requisite
* Twinkles - DC2-Run1.1-v4
* OM10 - 0.8
* LensPop
* GCRCatalogs - 0.6.14

### Extra python utility packages
* corner

### Build recipe
working directory : `/sps/lsst/users/lsstprod/desc/DC2-test`
get a local copy of /global/projecta/projectdirs/lsst/groups/SSim/DC2/agn_db_mbh_7.0_m_i_30.0.sqlite



