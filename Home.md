Welcome to the RESTORE wiki!
## The RESTORE tool
RESTORE is an automated program repair tool in and for Java.

The corresponding self-contained binary is also available as a [Jar file](https://github.com/restore2018/restore/blob/master/jaid-all.jar).

## Documentation
The [user manual](https://github.com/restore2018/restore/wiki/UserManual) explains how to use RESTORE for fixing and how to read the relevant output from a fixing session. The [developer manual](https://github.com/restore2018/restore/wiki/DeveloperManual) describes how to use the IntelliJ IDEA IDE for running/debugging RESTORE.

## Replication package for experiments using Defects4J faults (RESTORE)
### Experiment scripts
For someone not familiar with RESTORE and/or the Defects4J benchmark, it could take quite some time to set up and run the experiments; scripts in [Experiment_Scripts_RESTORE.zip](https://github.com/restore2018/restore/blob/master/experiment_script_restore.zip) will get you started with this. See `README.md` in the archive for how to use the scripts.

### Experimental results
RESTORE built at least one valid fix for 97 faults from Defects4J. The detailed results from running RESTORE on these faults are available in [Experimental_Results_RESTORE.zip](https://github.com/restore2018/restore/blob/master/restoreExperimentResult.zip), with high level [result summary](https://github.com/restore2018/restore/wiki/result-summary). For each fault, there is the file included in the archive. For example, take fault Chart1:

`Chart1.log` logs RESTORE's output. This file contains all the valid fixes RESTORE generated; the top 50 valid fixes have been manually inspected and the ones that are semantically equivalent to the human-written fix in Defects4J have been marked with the keyword #Correct#. If none of the top 50 fixes are correct, we continued the manual inspection of the other fixes and stopped when we find a correct one, or no more valid fixes are available. 


