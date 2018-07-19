
## Using phoSim to generate biases and darks

Since these files need to be ingested into a data repo using the standard LSST Stack scripts, e.g., `ingestImages.py`, the `obshistid` for these runs should be distinct from any possible visit number.  The `minion_1016` cadence has about ~2.4M visits, so `obshistid` values of `3000000` or greater should be ok.  Also, the validity time range for the ingested calibration products is centered on the observation time, so these runs should pick an MJD around the same time as the data we want to analyze.  Below we set `mjd = 59580` which corresponds to `2022-01-01 00:00:00`, the start date of `minion_1016`.

### Biases

`phosim.py bias.txt -o $PWD/bias-output -w $PWD -t 4`
where bias.txt contains:
```
nsnap 1
vistime 0.0
minsource 0
obshistid 3000000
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
mjd 59580
```
Example:
`/usr/bin/time -v phosim-hmk.py dark.txt -o $PWD/dark-output -w $PWD/dark-work --sensor science`

Reference: [phosim Walkthrough](https://bitbucket.org/phosim/phosim_release/wiki/Walkthrough)

## Creating calibration data products

### Repackage the phosim amplifier data
The phosim amplifier output data need to be repackaged into a format appropriate for use with the `obs_lsstCam` package.  For this purpose, we use the [`phosim_repackager.py`](https://github.com/LSSTDESC/desc_sim_utils/blob/master/bin.src/phosim_repackager.py) script in the [`desc_sim_utils`](https://github.com/LSSTDESC/desc_sim_utils) repo:
```
$ phosim_repackager.py bias-output
```
This will create a directory named `<visit>-<band>` (i.e., `3000000-r` for the above bias data) containing the repackaged files.

### Run the LSST Stack ingest and processing tasks

Make a data repo into which to ingest the `raw` data:
```
$ mkdir output
$ echo "lsst.obs.lsstCam.LsstCamMapper" > output/_mapper
```

Ingest the `raw` data, run `construct[Bias,Dark].py` and then ingest the data products into a calibration repository:
```
$ ingestImages.py output/ 3000000-r/*.fits --mode link
$ constructBias.py output/ --rerun jchiang/calib --longlog --id visit=3000000 --batch-type none
$ ingestCalibs.py output/ --output CALIB --validity 4000 output/rerun/jchiang/calib/bias/2022-01-01/*.fits \
    --mode copy
```
For the `construct*.py` scripts, the `--batch-type none` option may be replaced by `--cores <#cores>`.
Note that we've used the `--mode copy` option for `ingestCalibs.py` so that the `CALIB` folder can be moved or copied to other, possibly remote, locations.  The commands for processing and ingesting the dark frames are exactly the same except replacing `bias` by `dark` and setting the visit number appropriately.

The biases, darks, and flats have to be processed and ingested fully in that order, since the subsequent data products use the prior ones in the `construct[Dark,Flat].py` execution.   For darks and flats, the `--calib` option should be added:
```
$ constructDark.py output/ --rerun jchiang/calib --longlog --id visit=4000000 \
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
