## Requirements

Make sure [requirements](requirements) are complete.

## Installation

For this installation the Saxon JAR (e.g. `saxon-he-10.9.jar`) is assumed to be in `C:\saxon`.

1. Extract [the source code archive file](https://github.com/xspec/xspec/archive/master.zip) of the latest `master` branch, or alternatively clone the `master` branch of XSpec from GitHub:

   ```winbatch
   git clone https://github.com/xspec/xspec.git
   ```

   For this installation XSpec is assumed to be extracted or cloned to `C:\xspec`.

2. Open a command prompt and set up the Saxon environment variable. You can either set `SAXON_CP` to the full classpath containing the Saxon jar file:

   ```winbatch
   set SAXON_CP=C:\saxon\saxon-he-10.9.jar
   ```

   or, alternatively, set `SAXON_HOME` to the location of the Saxon jar file:

   ```winbatch
   set SAXON_HOME=C:\saxon
   ```

   Do not use quotation marks around the path in either variable, even if the directory path includes spaces, such as `C:\Program Files\Saxon\`.

   You can check that the environment variable is set with:

   ```winbatch
   set SAXON_
   ```

   ```console
   C:\>set SAXON_
   SAXON_CP=C:\saxon\saxon-he-10.9.jar
   ```

   `SAXON_CP` has precedence over `SAXON_HOME`.

   If you want to make the change permanent, set the environment variable in System Control Panel (or [`setx` command](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/setx)).

3. Test the batch script with this command:

   ```winbatch
   C:\xspec\bin\xspec.bat -h
   ```

   The output should be the following usage summary:

   ```console
   Usage: xspec [-t|-q|-s|-c|-j|-catalog file|-h] file

     file           the XSpec document
     -t             test an XSLT stylesheet (the default)
     -q             test an XQuery module (mutually exclusive with -t and -s)
     -s             test a Schematron schema (mutually exclusive with -t and -q)
     -c             output test coverage report (XSLT only)
     -j             output JUnit report
     -catalog file  use XML Catalog file to locate resources
     -e             treat failed tests as error
     -h             display this help message
   ```

Congratulations! You have successfully installed XSpec!

To make the XSpec script more portable and invoke it from anywhere, add `C:\xspec\bin` to your system path. To move `xspec.bat` out of the XSpec installation directory, you must set the environment variable `XSPEC_HOME` to the location where XSpec is stored.
