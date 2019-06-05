# JAID/Restore Developer Manual 
Since Restore is implemented on JAID, and share the same configuration with JAID, we use them interchangeably in this manual.

## Clone the Restore project 

The source code of Restore is hosted in a Git repository on `github.com`. Make a clone of the project using the following command, where `$JAID_DIR$` is a directory on your local machine:

```git clone https://github.com/restore2018/restore.git $JAID_DIR$```

## Open and compile the Restore project in IntelliJ IDEA

To open the Restore project in the IntelliJ IDEA IDE, go to `File/Open`, navigate to `$JAID_DIR$`, select `jaid.iml`, and click on OK.

The project assumes that a Java SDK, named `JAID_JDK`, of version 1.8 or later has been configured in the IDE. You could add this SDK at `File/Project Structures/Project Settings/Project/Project SDK`. Once the SDK has been properly configured, you should be able to compile Restore with no problem.

## Run/Debug Restore within IntelliJ IDEA

Refer to IntelliJ IDEA's documentation for configuring command line arguments for Restore. See the JAID [user manual](https://github.com/restore2018/restore/wiki/UserManual) for the list of supported command line arguments. 

An example faulty project is provided in folder `$JAID_DIR$/example` for demonstration. To run/debug Restore on the project, you need to modify `$JAID_DIR$/example/fixja.properties` to match the local settings on your machine and refer to the figure below to add a configuration:  
![config](https://github.com/restore2018/restore/blob/master/img/how-to-config.png)
[Back to Home](https://github.com/restore2018/restore/wiki)