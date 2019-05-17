*Authors: Fabio Hernandez, Johann Cohen-Tanugi, Heather Kelly, xx*

*Latest revision: 2019-02-11*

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
`imSim v0.4.0` ??

`lsst_distrib w_2019_17`  TBD

`LSSTDESC/ImageProcessingPiplines branch dc2/run2.1`

## Image simulation
A dataset of simulated images will be produced at NERSC and ANL using `imSim v0.4.0`. (is this the correct version of imSim??)

The repository of those images, regardless of where they are processed, will be located at NERSC under directory

```
/global/projecta/projectdirs/lsst/production/DC2_ImSim/Run2.1i/sim
```

The images themselves (FITS files) and associated supporting data (e.g. centroids) will be located under that top directory, organized following some criteria still to be defined.

The first two years are available here:

```
/global/projecta/projectdirs/lsst/production/DC2_ImSim/Run2.1i/sim/y1-y2-wfd
```

The data resulting of the simulation process will be progressively transferred from NERSC to CC-IN2P3 to be processed there. It is desirable these transfers to be triggered as soon as a coherent subset of images (and their necessary supporting data, if any) is present at NERSC.  

A SQLite database is available at NERSC containing both `visits` and `files` tables which indicate the status of the processing and any quality control checking performed on the files. This database is located at:

```
/global/projecta/projectdirs/lsst/production/DC2_ImSim/Run2.1i/sim/sqlite_tracking_v1.db
```

At CC-IN2P3, the **simulated datasets** will be stored under

```
$IN2P3_DATASETS/sim
```

The namespace at CC-IN2P3 under that directory will mirror the one at NERSC under the top directory at that site. Note that this is not strictly necessary for the image processing software to work, but is considered useful for humans.


***Pending questions***:

* Is the top directory for simulated raw data at NERSC mentioned above the correct one?  
    * HMK: corrected the simulated raw directory
* How the simulated images will be organized under the top directory (by site of production, by visit, by tract, by patch, etc.)? See `/global/cscratch1/sd/desc/DC2/Run2.1i/sim/y1-y2-wfd` for an example of how currently the data is organized (by sets of visits and then under each individual visit directory the files are named by raft, sensor and filter e.g. there are `lsst_a_693446_R01_S12_i.fits` and `centroid_693446_R01_S12_i.txt.gz`).
* How will we determine that a particular subset of the images present at NERSC are ready to be transferred to CC-IN2P3 and what files/directories belonging to that subset can be transferred?
    * We hope to utilize the new DB under development for Run2.1i production that will include information about completed visits.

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

### Step 6: Transfer

***Transfer protocol description***

To be filled by @airnandez

***Content of transfer for a given production at CC***

The top directory at CC will always be `$IN2P3_DATAPRODUCTS`. It will contain the following files and directories that need to be replicated or documented in the NERSC top directory: `CALIB`, `calibrations` and `ref_cats` directories, and `_mapper` and `registry.sqlite3` files. A given production will also include one or several directories under the `rerun` directory located in the top directory. While their naming will have to be provided before the transfer, there should be : 
* a "calexp" directory where the following directories and files will be transferred

   * calexp
   * config
   * repositoryCfg.yaml
   * singleFrameDriver_metadata
   * src
   * tracts_mapping.sqlite3
   * srcMatch
   * schema
   * if they exist: calexp_camera and skyCorr


* a "coadd" directory where the following directories and files will be transferred

   * config
   * deepCoadd
   * deepCoadd-results
   * repositoryCfg.yaml
   * schema