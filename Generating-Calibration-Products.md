
## Using phoSim to generate biases and darks

Since these files need to be ingested into a data repo using the standard LSST Stack scripts, e.g., `ingestImages.py`, the `obshistid` for these runs should be distinct from any possible visit number.  The `minion_1016` cadence has about ~2.4M visits, so `obshistid` values of `3000000` or greater should be ok.  Note that the `seed` should be set to the `obshistid`, following our convention for sky images, so that the random sequence is different for each visit.  Also, the validity time range for the ingested calibration products is centered on the observation time, so these runs should pick an MJD around the same time as the data we want to analyze.  Below we set `mjd = 59580` which corresponds to `2022-01-01 00:00:00`, the start date of `minion_1016`.

### Biases

`phosim.py bias.txt -o $PWD/bias-output -w $PWD -t 4`
where bias.txt contains:
```
nsnap 1
vistime 0.0
minsource 0
obshistid 3000000
seed 3000000
mjd 59580
```

### Darks

Note the need to exclude the corner rafts, edited phosim.py trimObjects:
```
          # See if we limit ourselves to a specific set of chipID (seperated by "|").
          if sensors == 'science':
               # Remove corner rafts R00 R04 R40 R44
               corners = ["R00", "R04", "R40", "R44"]
               for i in range(len(chipID)):
                   for j in corners:
                       if j in chipID[i]:
                           runFlag[i]=0
          elif sensors != 'all':
```

dark.txt contains:
```
nsnap 1
vistime 150.0
minsource 0
telconfig 1
obshistid 4000000
seed 4000000
mjd 59580
```
Example:
`/usr/bin/time -v phosim-hmk.py dark.txt -o $PWD/dark-output -w $PWD/dark-work --sensor science`

Reference: [phosim Walkthrough](https://bitbucket.org/phosim/phosim_release/wiki/Walkthrough)

## Using imSim to generate biases, darks, and flats
### Biases and Darks
For making bias and dark frames, use the [`make_dark_frames.py`](https://github.com/LSSTDESC/desc_sim_utils/blob/master/bin.src/make_dark_frames.py) script in the [desc_sims_utils repository](https://github.com/LSSTDESC/desc_sim_utils).  To generate `nvisits` of bias frames, use an `exptime` of zero seconds:
```
$ make_dark_frames.py <visit0> --nvisits <nvisits> --exptime 0 --processes <num_processes>
```
By convention, as with phosim, one should set the initial visit number `visit0` such that all of the visits are in the range `3000000`-`3999999`.  If multiple cores are available, one can set `num_processes` to the number of visits to run concurrently.

To make dark frames, set `exptime` to some reasonably long exposure time, e.g., 500 seconds:
```
$ make_dark_frames.py <visit0> --nvisits <nvisits> --exptime 500 --processes <num_processes>
```
The visit numbers for dark frames should chosen to be in the range `4000000`-`4999999`.
`make_dark_frames.py` generates `raw` files directly, i.e., there will be no eimages.

### Flats
There is a `make_flats.py` executable in the imSim package, but [`make_flats_multi.py`](https://github.com/LSSTDESC/desc_sim_utils/blob/master/bin.src/make_flats_multi.py) in [desc_sim_utils](https://github.com/LSSTDESC/desc_sim_utils) has been written to generate the data for the sensors in parallel in a manner suitable for running in batch on multicore nodes such as Cori-KNL:
```
$ make_flats_multi.py <visit> --processes <num_processes> --counts_per_iter 4000 --niter=20
```
For flats, we've adopted the convention that the visits should be in the range `5000000`-`5999999`.

#### Flats for brighter-fatter kernel estimation
Using the default settings as shown above will create flats by adding 4000 e-/pixel over 20 iterations, thereby allowing the sensor model in galsim to recompute the pixel boundary shifts from the brighter-fatter effect at each iteration.  

For the brighter-fatter kernel calculation (using [`makeBrighterFatterKernel.py`](https://github.com/lsst/cp_pipe/blob/master/bin.src/makeBrighterFatterKernel.py)), Craig Lage has recommended generating 4 flat pairs at each of 5 different flux levels -- 20k, 40k, 60k, 80k, 100k e-/pixel -- for a total of 20 pairs of flats.  The flux levels would be controlled via `--niter`, i.e.,
```
$ make_flats_multi.py 5000100 --processes <num_processes> --counts_per_iter 4000 --niter=5      # 20k e-/pixel
$ make_flats_multi.py 5000200 --processes <num_processes> --counts_per_iter 4000 --niter=10     # 40k e-/pixel
etc....
```
#### Flats for flat-fielding correction
For simply doing the flat-fielding correction, we don't need the brighter-fatter to be modeled at such high fidelity, so using `--counts_per_iter 80000 --niter=1` would be sufficient. As a result, the code would run in minutes rather than hours on Cori-KNL.

## Creating calibration data products

### Repackage the phosim amplifier data
The phosim amplifier output data need to be repackaged into a format appropriate for use with the `obs_lsst` package.  For this purpose, we use the [`phosim_repackager.py`](https://github.com/LSSTDESC/desc_sim_utils/blob/master/bin.src/phosim_repackager.py) script in the [`desc_sim_utils`](https://github.com/LSSTDESC/desc_sim_utils) repo:
```
$ phosim_repackager.py bias-output
```
This will create a directory named `<visit>-<band>` (i.e., `3000000-r` for the above bias data) containing the repackaged files.

### Run the LSST Stack ingest and processing tasks

Make a data repo into which to ingest the `raw` data, selecting the mapper that corresponds to the simulated data:
```
$ mkdir output
$ echo "lsst.obs.lsst.phosim.PhosimMapper" > output/_mapper    # for phosim data
$ echo "lsst.obs.lsst.imsim.ImsimMapper" > output/_mapper      # for imsim data
```

Ingest the `raw` data, run `construct[Bias,Dark].py`, and then ingest the data products into a calibration repository:
```
$ ingestImages.py output/ 30000*/*.fits --mode link
$ constructBias.py output/ --rerun jchiang/calib --longlog --id visit=3000000..3000010 --batch-type none
$ ingestCalibs.py output/ --output CALIB --validity 4000 output/rerun/jchiang/calib/bias/2022-01-01/*.fits \
    --mode copy
```
For the image ingest, we use the glob pattern `30000*/*.fits` so that all of the bias frame visits are processed; and for the `constructBias.py` step, we use `visit=3000000..3000009` to indicate that range of visits are to be included in the bias calibration products.  In practice, all of the available visits for a given set of bias acquisitions would be included.  For the `construct*.py` scripts, the `--batch-type none` option may be replaced by `--cores <#cores>`.  Note that we've used the `--mode copy` option for `ingestCalibs.py` so that the `CALIB` folder can be moved or copied to other, possibly remote, locations.  The commands for processing and ingesting the dark frames are exactly the same except replacing `bias` by `dark` and setting the visit number appropriately.

The biases, darks, and flats have to be processed and ingested fully in that order, since the subsequent data products use the prior ones in the `construct[Dark,Flat].py` execution.   For darks and flats, the `--calib` option should be added:
```
$ constructDark.py output/ --rerun jchiang/calib --longlog --id visit=4000000..4000010 \
    --batch-type none --calib CALIB
```

## Sky and Dome Flats

For dome flats, a stack of relatively low intensity (~10k e-/pixel) "dome exposures" are made for each band. These flats would be repackaged, ingested, and processed exactly the same way as for sky data.

To produce flats from sky data, one needs a large number of visits for each band to have been repackaged and ingested as `raw` data.  Flat calibration products are produced for each band, and can optionally be produced at the raft or ccd level by giving a more complete `dataId`:
```
$ constructFlat.py input --rerun boutigny/calib --longlog --id filter=g [raftName=Rxx [detectorName=Sxx]] \
    --batch-type none
```
For flats built at scales larger than a single CCD, because of the need to have consistent scaling across the focal plane, the cleanest way is to use complete visits (i.e., all 189 sensors). Unfortunately for `Run1.2p` there are only a limited number of complete visits, especially for u and g bands. The procedure is then to construct sky flats for each CCD then run `processCcd.py` on all the visits and use the CCD median `mag0Flux` to reweight each flat taking the central CCD `R22` - `S11` as an arbitrary reference. 

Once the individual CCD sky flats has been produced, one need to ingest them and then tweak the `CALIB` directories and sqlite3 database in order to make things consistent.


Assuming that the g band sky flats are located in `input/rerun/boutigny/calib/flat/g/`:
```
ingestCalibs.py input --output input/CALIB --validity 4000 input/rerun/boutigny/calib/flat/g/*/*.fits --mode copy
```
Looking at `CALIB/flat/g` we see that the 189 sky flats are spread over several directories.

```
2022-12-22  2022-12-28  2023-01-02  2023-01-07  2023-01-12  2023-01-18  2023-01-25  2023-01-30  2023-02-04  2023-02-12  2023-02-22  2023-03-02
2022-12-12  2022-12-23  2022-12-29  2023-01-03  2023-01-08  2023-01-13  2023-01-19  2023-01-26  2023-01-31  2023-02-07  2023-02-16  2023-02-24  2023-03-03
2022-12-15  2022-12-25  2022-12-30  2023-01-04  2023-01-09  2023-01-14  2023-01-20  2023-01-27  2023-02-01  2023-02-08  2023-02-17  2023-02-25  2023-03-04
2022-12-17  2022-12-26  2022-12-31  2023-01-05  2023-01-10  2023-01-15  2023-01-22  2023-01-28  2023-02-02  2023-02-10  2023-02-19  2023-02-27  2023-03-06
2022-12-18  2022-12-27  2023-01-01  2023-01-06  2023-01-11  2023-01-17  2023-01-24  2023-01-29  2023-02-03  2023-02-11  2023-02-20  2023-02-28  2023-03-08
```

We are going to collect everything in a single directory:

```
mkdir 2022-11-21 
cd 2022-11-21 
cp ../*/*.fits .
```
Note that `2022-11-21` is completely arbitrary.

We then need to fix the sky flats' names in order to make them coherent with the directory name which correspond to the calibration date:

```
[lsstprod@cca002 2022-11-21]$ cat fixNames.py 
import os
from os import listdir
from os.path import isfile, join

dir = '/sps/lsst/users/lsstprod/desc/DC2-test/newCam/input/CALIB/flat/g/2022-11-21'
files = [f for f in listdir(dir) if (isfile(join(dir, f)) and os.path.splitext(f)[1] == ".fits")]

for f in files:
    pref = f[:22]
    newName = pref + '2022-11-21.fits'
    os.rename(f, newName )
```
We can then delete all the directories but `2022-11-21`

The next step is to fix `calibRegistry.sqlite3` to make it coherent. This is done using a script:

```
cd input/CALIB
cat update_valid_range_flat.py
import sqlite3

conn = sqlite3.connect('calibRegistry.sqlite3')

cursor = conn.cursor()
for table in 'flat'.split():
    sql = 'update {} set calibDate="2022-11-21", validStart="1998-01-01", validEnd="2033-01-01" where id>0'.format(table)
    cursor.execute(sql)
cursor.close()
conn.commit()
```
Once the `calibRegistry.sqlite3` is fixed we can run `processCcd.py / singleFrameDriver.py` on all the visits used to generate the flats in order to get compute the median vulue of the CCD's `mag0Flux`. This quantity will then be used to reweight each flat taking the central CCD `R22` - `S11` as an arbitrary reference. This is done using the [`weightFlats.py`](https://github.com/LSSTDESC/ImageProcessingPipelines/blob/u/boutigny/dev/python/util/weightFlats.py) script.
