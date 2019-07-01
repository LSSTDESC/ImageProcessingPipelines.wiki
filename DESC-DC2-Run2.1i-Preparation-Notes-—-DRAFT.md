*Authors: Fabio Hernandez, Johann Cohen-Tanugi, Heather Kelly, xx*

## Introduction
The goal of this document is to record the objectives and agreed conventions for perfoming the **DESC DC2 Run2.1i**, with a special focus on keeping the information needed for the people involved in the computing operations of this exercise.

We make a deliberate effort to avoid jargon, so that this document can be understood by newcomers, including non scientists.

_______
***WARNING WARNING WARNING***: this is a working document meant to help us identify all the questions we need to find an answer for preparing this challenge. If you know the answers to some of these questions, please update this document.
_______

## Data challenge overview
A dataset of simulated images as would be produced by the LSST camera will be generated and then processed using the LSST science pipelines (a.k.a. *the stack*). The end product of the exercise is a catalog of astronomical objects that will be used for scientific studies.

Both the simulated images, the result of their processing and the catalogs will be centrally located at NERSC. Generation of simulated images and the processing of those images will be performed in several sites (see below).

## Coordination team
The DESC people coordinating this exercise are:

* Katrin Heitman : overall coordination
* Jim Chiang :  Imsim/Stack expertise
* Heather Kelly : NERSC setups and infrastructure, pipeline development; DC2-DM co-coordinator
* Johann Cohen-Tanugi : CC setup and pipeline development; DC2-DM co-coordinator
* XXXX : NERSC image simulation processing management (Antonio, Tom?)
* XXXX : Reference catalog production (Scott?)

Please contact them if you have any question.

***Pending questions***:

* Who are the people coordinating this exercise?

## Conventions used in this document

For simplicity, hereafter we use the following naming conventions. We aim at using file naming conventions which make discovery of data location possible and hopefully obvious for humans, without needing to refer to documentation or sophisticated tools.

To refer to CC-IN2P3 directories relevant for this challenge we use:

| Key                  | Directory path                            |
|---------------------:|:------------------------------------------|
| `IN2P3_DATASETS`     | `/sps/lsst/datasets/desc/DC2/Run2.1i`     |
| `IN2P3_DATAPRODUCTS` | `/sps/lsst/dataproducts/desc/DC2/Run2.1i/<stack version identifier>` |

More detailed information about the working environment for LSST/DESC at CC-IN2P3 is available in [this documentation](https://doc.lsst.eu).

## Software Versions
`imsim v0.5.0`

`lsst_distrib w_2019_17`  TBD

`LSSTDESC/ImageProcessingPiplines branch dc2/run2.1`

## Image simulation
A dataset of simulated images will be produced at NERSC and ANL using `imsim v0.5.0`.

The repository of those images, regardless of where they are processed, will be located at NERSC under directory

```
/global/projecta/projectdirs/lsst/production/DC2_ImSim/Run2.1i/sim
```

The images themselves (FITS files) and associated supporting data (e.g. centroids) are located under that top directory. Under that directory, the simulated data is organized per year(s) with explicit naming for each directory (e.g. `y1-y2-wfd`, `y3-wfd`, etc.). Under that year directory, there is a directory per range of visits (e.g. `00000000to00071840`) and inside it there is a directory per visit, named after the visit identifier (e.g. `00002168`). All the files belonging to the same visit (images, centroids, checkpoints, etc.) are located under a single directory.

For instance, files belonging to visit `00002168` are located as shown below:

```
/global/projecta/projectdirs/lsst/production/DC2_ImSim/Run2.1i/sim
`-- y1-y2-wfd
    `-- 00000000to00071840
        `-- 00002168
            `-- lsst_a_2168_*.fits
```

In addition, a SQLite database is used for keeping track of the progress of the simulation campaign. This database contains information about the visits already simulated, the files belonging to each visit and the status of the quality control checking performed on each file, among other things. The details of the database schema are discussed in [this issue](https://github.com/LSSTDESC/ALCF_1.2i/issues/33). This database is located at NERSC at path:

```
/global/projecta/projectdirs/lsst/production/DC2_ImSim/Run2.1i/sim/sqlite_tracking_v1.db
```

The data resulting of the simulation process is progressively transferred from NERSC to CC-IN2P3 to be processed there. The information in the database is used to drive the transfer process and therefore to determine the files that need to be transferred to CC-IN2P3.

At CC-IN2P3, the **simulated datasets** will be stored under

```
$IN2P3_DATASETS/sim
```

The namespace at CC-IN2P3 under that directory will mirror the one under the top directory at NERSC. Note that this is not strictly necessary for the image processing software to work, but is considered useful for humans.

## Calibration data
Several types of calibration data (e.g. bias, dark, flat, BF kernels, etc.) are needed to be present at CC-IN2P3 so image processing can be performed.

At NERSC, raw calibration data will be stored under

```
/global/projecta/projectdirs/lsst/production/DC2_ImSim/Run2.1i/calib_raw_files
```
At NERSC, calibration products will be stored under

```
/global/projecta/projectdirs/lsst/production/DC2_ImSim/Run2.1i/CALIB
```
At NERSC, the Brighter Fatter kernels are available under

```
/global/projecta/projectdirs/lsst/production/DC2_ImSim/Run2.1i/CALIB/bfkernels-v1/calibrations
```

At CC-IN2P3, **raw calibration data** will be stored under

```
$IN2P3_DATASETS/raw_calib
```

in directories with self-explanatory names, e.g. `bias`, `dark`, `flats`, etc.

At CC-IN2P3, **calibration products** resulting of local processing of raw calibration data will be stored under 

```
$IN2P3_DATAPRODUCTS/CALIB
```


***Pending questions***:

* Can we agree on the namespace conventions to use both at NERSC and CC-IN2P3 for raw calibration data?
* Is the location of calibration products at CC-IN2P3 correct?


## Reference catalogs
Reference catalogs must be present at CC-IN2P3 for image processing. Those catalogs will be stored at NERSC at

```
/global/projecta/projectdirs/lsst/production/DC2_ImSim/Run2.1i/ref_cats
```

and transferred to CC-IN2P3 to be stored under

```
$IN2P3_DATAPRODUCTS/ref_cats
```
For use in DM processing, the reference catalog is first ingested into a DMstack repository using the `ingestReferenceCatalog.py` task in conjunction with our own configuration file, [DC2_run21_ingestRefConfig.py](https://github.com/LSSTDESC/ImageProcessingPipelines/blob/dc2/run2.1/configs/DC2_run21_ingestRefConfig.py), stored in the `LSSTDESC/ImageProcessingPipelines` repository.  The output of this ingest will be stored under

```
$IN2P3_DATAPRODUCTS/ref_cats/cal_ref_cat
```

***Pending questions***:

* Is the location of the reference catalogs at CC-IN2P3 the correct one?


## Image processing
Image processing is composed of a sequence of processing steps. In each step, one or more command line tasks included in the LSST science pipelines are executed.

Image processing will be performed using the batch farm at CC-IN2P3. The orchestration of the batch jobs for performing each of the stages of the processing will be done using SLAC's [SRS Pipeline](https://www.slac.stanford.edu/exp/glast/workbook/sciToolsData/sca_workbook/srs_genericPipeline/2_introduction.html).

The compute nodes of the batch farm use the agreed version(s) of LSST science pipelines available under 

```
/cvmfs/sw.lsst.eu/linux-x86_64/lsst_distrib
```

(see [sw.lsst.eu](https://sw.lsst.eu) for details).

### DM Processing Naming Convention
* We will use labels such as (dr1, dr2, dr3, y1, y2, ...) to refer to different choices of subsets of data to analyze.
* We will use v1, v2, v3 to refer to different pipeline processing versions/configs.

| DPDD Label | DM Rerun Label | Time Range | Description                   |
| ---------- | -------------- | ---------- | ----------------------------- |
| dr1a_v1    | coadd-dr1a-v1  | 1st 6 mths | currently coadd-v1            |
| dr1b_v1    | coadd-dr1b-v1  | 6 mths     |                               | 
| dr2_v1     | coadd-dr2-v1   | 1st year   |                               |
| dr3_v1     | coadd-dr3-v1   | 1st 2 years|                               |
| dr4_v1     | coadd-dr4-v1   | 1st 3 years|                               |     

### DM processing configuration
The default set of configuration files is stored in the DMstack `obs_lsst` package under `obs_lsst/config`.

### Step 0: repository management
Setting up a DM repository area requires some preliminary steps which may be performed either by a setup script or the workflow.  

#### Repository Naming convention and Initial Preparation
We will name our repositories, after the release of the DMstack used for processing, i.e. `w_2019_14`. In the document, this will be generically referred to as `repo`.

Underneath the `repo` directory, there needs to be a file named `_mapper` which is used by the DMstack code to identify the type of data being processing.  For imSim data, `_mapper` contains one line: 
```
lsst.obs.lsst.imsim.ImsimMapper
```

Alongside the `_mapper` file, a copy of the `CALIB` directory is added.

The `ref_cats` directory is also copied into this top-level directory.

The Brighter Fatter kernels are stored under this top-level directory in a `calibrations` subdirectory which is dictated by the configuration in the `obs_lsst` `lsstCamMapper.yaml` file.

### Step 1: image ingestion
The purpose of this step is to prepare the data to be used by the LSST science pipelines. In particular, in this step we generate the data necessary for the *Data Butler* to determine the physical location of the simulated images and their contents.

The command line task used in this step is `ingestDriver.py`.

Past experience with image ingestion shows that depending on the number of files to process, this step can take a long time. Some experimentation is required to explore how this step can be improved, for instance, by ingesting several file sets in parallel, and intelligently merging the results into a single registry.

The output of this step is a registry understandable by the Data Butler. That output will be located at

```
$IN2P3_DATAPRODUCTS/????/repo/raw
```

***Pending questions***:

* What is precisely the convention regarding the location of the files produced by the Butler after ingestion?
    * `repo/raw`
* Can the image ingestion step made faster?
    * HMK: Increasing the number of cores used helps, up to a point.  At NERSC on haswell or KNL, using `--cores 20` speeds things up. Also making sure to use the default `--mode link` to avoid copying the files.

### Step 2: generation of calibrated exposures
The purpose of this step is to produce calibrated exposures.

The command line task used in this step is `singleFrameDriver.py`. In a batch job, a single visit will be processed using 8 CPU cores. Each visit is composed of up to 189 sensors.

The output of this step are calibrated exposures which will be located at:

```
$IN2P3_DATAPRODUCTS/???/repo/rerun/calexp-v#
```

It seems desirable that (at least a subset of) the calibrated exposures produced in this step be promptly transferred to NERSC for purposes of quality assurance by scientist who will inspect them.

In this step, in addition to the calibrated exposures themselves, we need some bookkeeping to keep track of the visits where processing has finished and somehow determine the list of files which where produced by the processing of each of those visits, so that we can trigger the transfer of those files to NERSC.

At NERSC, calibrated exposures will be stored under:

```
/global/projecta/projectdirs/lsst/production/DC2_ImSim/Run2.1i/desc_dm_drp/<repoName>/rerun/calexp-v#
```

***Pending questions***:

* How to determine what is the right granularity for the purposes of quality assurance purposes? Is it a single visit?
    * HMK: What number of cores are available at IN2P3 for this processing?  I think it may also be worth experimenting with using processCcd.py and setting the number of processes.  That seems to run faster than using singleFrameDriver.py in conjunction with the SRS workflow at NERSC.
* How specifically are we going to perform the bookkeeping of this step to keep record of what visits have already been processed and what visits are pending processing?
* Is the granularity of processing (i.e. a single visit per batch job) the right one to balance the overhead of the job lifecycle management performed by the batch system, the overhead of the workflow management system (SRS in this case) and the execution time needed by a batch job to process a single visit?

### Step 2a: sky correction 
TBD

### Step 3: image coaddition
The purpose of this step is to produce coadded images and to detect sources. The processing is performed for each filter separately.

The command line task used in this step is `coaddDriver.py`. Each tract is processed independently in a batch job using 8 CPU cores.

The data resulting from this step is stored at CC-IN2P3 at:

```
$IN2P3_DATAPRODUCTS/???/repo/rerun/coadd-v#
```

***Pending questions***:

* What is the location of the coadded images?
* Is the the data produced in this step to be transferred to NERSC? If so, how do we determine when we can trigger the transfers?
* Is 8 cores the most that is available for this processing step at IN2P3?

### Step 4: multi-band processing
The purpose of this step is to produce ...

The command line task used in this step is `multibandDriver.py`. The processing is performed by including the images for all filters per patch. A batch job typically process 2 patches. The observed execution time for this kind of jobs is rather long (~72 hours) and sometimes those jobs reach the maximum duration time for the queue they are submitted to. Some reconfiguration of the batch system queues at CC-IN2P3 may be needed to better accommodate this kind of jobs, but we need first to understand their execution profile.

The output of this step is stored at CC-IN2P3 at:

```
$IN2P3_DATAPRODUCTS/???/repo/rerun/multiband-v#
```


***Pending questions***:

* What is a good description of the purpose of this step?
* Can we identify the limiting factor for this kind of jobs (e.g. CPU speed, memory, I/O bandwidth) ?
* What is the location of the results of this kind of processing?


### Step 5: generation of catalogs
The purpose of this step is to produce the celestial objects data resulting from the previous image processing steps in a format suitable for scientific analysis. Concrete examples of formats are the ones accepted by tools such as are Apache Spark and relational databases.

The files generated in this step will be stored at CC-IN2P3 at:

```
$IN2P3_DATAPRODUCTS/????
```

***Pending questions***:

* What is the location of the catalog files?
* When the data produced in this step will be transferred to NERSC?

### Step 6: Transfer of data products to NERSC

***Content of transfer for a given production at CC***

The top directory at CC will always be `$IN2P3_DATAPRODUCTS`. It will contain the following files and directories that need to be replicated or documented in the NERSC top directory: 
* `CALIB/`
* `calibrations/`
* `dpdd/`
* `ref_cats/`
* `registry.sqlite3`
* `_mapper`

A given production will also include one or several directories under the `rerun/` directory located in the top directory. While their naming will have to be provided before the transfer, there should be: 

* a *"calexp"* directory where the following directories and files will be transferred

   * `calexp/`
   * `config/`
   * `deepCoadd/`
   * `icSrc/`
   * `repositoryCfg.yaml`
   * `schema/`
   * `singleFrameDriver_metadata/`
   * `skyCorr/` (may not exist)
   * `src/`
   * `srcMatch/`
   * `tracts_mapping.sqlite3`
   * Excluding
     * `calexp_camera/`
     * `postISRCCD/`

* a *"coadd"* directory where the following directories and files will be transferred

   * `config/`
      * Excluding: `coaddDriver.py~*`
   * `deepCoadd/`
       * Excluding
           * `deepCoadd/<filter>/<tract>/<patch>/warp-*`
           * `deepCoadd/<filter>/<tract>/<patch>/psfMatchedWarp-*`
   * `deepCoadd-results/`
   * `repositoryCfg.yaml`
   * `schema/`