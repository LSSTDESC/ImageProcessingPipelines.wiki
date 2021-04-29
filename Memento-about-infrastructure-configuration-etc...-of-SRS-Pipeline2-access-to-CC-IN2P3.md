# Infrastructure
The access of SRS-P2 to the CC-IN2P3 proceeds through a VM named ccosvms0174, where the SRS-P2 runs. It listens on ports 1096 (perhaps not needed anymore) 1097 1099 coming from 134.79.129.63, aka scalnx-v01.slac.stanford.edu.

The submitting login is named descprod, which only exists in the VM (not a global CC unix account). To switch to descprod, you need to `sudo -u descprod -i` assuming that you are in the list of authorized sudoers for descprod (as of this writeup users tanugi, fouchez, nchotard, gris, jreyes, vulpescu, fabio).

It may be needed to restart the SRS services on the VM, in which case as `descprod` go to `/pbs/home/d/descprod/Pipeline2/bsub` and launch `./srs-sub-dev`.

## Execution
The user who launches the daemon is the owner of the submitted jobs. In that respect, `descprod` or `lsstprod` can both end up sending jobs. The added subtlety is that each do so with its own policy flag, either `P_lsst_desc` or `P_lsst_prod`. This is added to the batch command builder in `./srs-sub-dev`:

`/usr/bin/java -verbose -Djava.util.logging.config.file=~/descprod/Pipeline2/bsub/logging.grid.properties \
     -Dorg.srs.jobcontrol.ge.group="P_lsst_desc" \
     org.srs.jobcontrol.gridEngine.gridEngineJobControlService &`

## Compilation
One needs a recent version of JDK and Maven. They can be set up from `/pbs/throng/lsst/users/tanugi/software`:
`export PATH=/pbs/throng/lsst/users/tanugi/software/apache-maven-3.5.3/bin:/pbs/throng/lsst/users/tanugi/software/jdk1.8.0_161/jre/bin:$PATH`
Then it is just a matter of executing :
```
svn co svn+ssh://svn.slac.stanford.edu/nfs/slac/g/srs/subversion/org-srs-jobcontrol/trunk org-srs-jobcontrol
cd org-srs-jobcontrol/
mvn install
```
Issue tracker for the pipeline is [https://jira.slac.stanford.edu/projects/SRS/summary](https://jira.slac.stanford.edu/projects/SRS/summary).
This will create the jar file in the target folder.
# Compute power
For 2018, we asked 50M CPU hours, which is not far off from our allocated 400 CPU cores (split in quarters is Q1: 10M, Q2: 10M, Q3: 10M, Q4: 20M)