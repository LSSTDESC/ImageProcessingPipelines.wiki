
## Using phoSim to generate biases and darks

### Biases

`phosim.py bias.txt -o $PWD/output -w $PWD -t 4`
where bias.txt contains:
```
snap 1
vistime 0.0
minsource 0
obshistid 9999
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
obshistid 9999
```
Example:
`/usr/bin/time -v phosim-hmk.py dark.txt -o $PWD/dark-output -w $PWD/dark-work --sensor science`

Reference: [phosim Walkthrough](https://bitbucket.org/phosim/phosim_release/wiki/Walkthrough)

## Flats

## constructFlats