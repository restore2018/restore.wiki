# JAID/Restore Developer Manual 
Since Restore is implemented on JAID, and share the same configuration with JAID, we use them interchangeably in this manual.

## Download the Restore project 

The source code of Restore is given in the zip file restoreSourceCode.zip. 

## Open and compile the Restore project in IntelliJ IDEA

To open the Restore project in the IntelliJ IDEA IDE, go to `File/Open`, navigate to `$JAID_DIR$`, select `fixja`, and click on OK.

The project assumes that a Java SDK, named `JAID_JDK`, of version 1.8 or later has been configured in the IDE. You could add this SDK at `File/Project Structures/Project Settings/Project/Project SDK`. Once the SDK has been properly configured, you should be able to compile Restore with no problem.

## Run/Debug Restore within IntelliJ IDEA

Refer to IntelliJ IDEA's documentation for configuring command line arguments for Restore. See the JAID [user manual] for the list of supported command line arguments. Besides the original arguments used in JAID, Restore provides several specific arguments: 

|Argument Name|Explanation|
|--- |--- |
|isRestore|Whether it conducts restore or JAID.|
|isApplyExtensionAction|Whether it allows extended fix actions provided by restore.|
|RestoreSampleRatio|Step length of iteration for retrospective fault localization, range from 1~100, 10 by default.|
|RestoreInitialSampleRatio|Initial value of sample ratio for retrospective fault localization, ranging from 1~100, 10 by default.|
|mbflSuspiciousLoc|The number of suspicious locations returned by mutation-based fault localization, 5 by default.|

An example faulty project is provided in folder `$JAID_DIR$/example` for demonstration. To run/debug Restore on the project, you need to modify `$JAID_DIR$/example/fixja.properties` to match the local settings on your machine and refer to the configuration below:  
Main class: hk.polyu.comp.restore.Application
Vm options: -ea
Program arguments: --JaidSettingFile $JAID_DIR$/example/fixja.properties --isRestore true --isApplyExtensionAction true --RestoreSampleRatio 10 --RestoreInitialSampleRatio 10 --mbflSuspiciousLoc 5
