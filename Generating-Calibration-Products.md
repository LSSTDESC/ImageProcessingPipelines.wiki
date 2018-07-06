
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

To produce flats from sky data, one needs a large number of visits for each band to have been repackaged and ingested as `raw` data.  Flat calibration products are produced for each band, and can optionally be produced at the raft or ccd level by giving a more complete `dataId`:
```
$ constructFlat.py output/ --rerun jchiang/calib --longlog --id filter=u [raft=Rxx [ccd=Sxx]] \
    --batch-type none --calib CALIB
```
For flats built at scales larger than a single CCD, because of the need to have consistent scaling across the focal plane, only complete visits (i.e., all 189 sensors) can be used.

For dome flats, a stack of relatively low intensity (~10k e-/pixel) "dome exposures" are made for each band. These flats would be repackaged, ingested, and processed exactly the same way as for sky data.