## Requirements

Make sure [requirements](requirements) are complete.

## Installation

1. Extract [the source code archive file](https://github.com/xspec/xspec/archive/main.zip) of the latest `main` branch, or alternatively clone the `main` branch of XSpec from GitHub:

   ```winbatch
   git clone https://github.com/xspec/xspec.git
   ```

   For this installation XSpec is assumed to be extracted or cloned to `C:\xspec`.

2. Open a command prompt and set up the Saxon environment variable, `SAXON_CP` or `SAXON_HOME`.

   If testing XSLT, XQuery or Schematron, set `SAXON_CP` to the Saxon jar file or set `SAXON_HOME` to the directory that contains the Saxon jar file:

   ```winbatch
   set SAXON_CP=C:\saxon\saxon-he-12.9.jar
   ```

   ```winbatch
   set SAXON_HOME=C:\saxon
   ```

   (**New in v4.0**) If testing XProc using XML Calabash, set `SAXON_CP` to the XML Calabash 3 jar file:

   ```winbatch
   set SAXON_CP=C:\xmlcalabash\xmlcalabash-app-3.0.45.jar
   ```

   (**New in v4.1**) If testing XProc using MorganaXProc-IIIee, set `SAXON_CP` to the full classpath for invoking MorganaXProc-IIIee. The classpath includes the main jar file, Saxon (for version 12, list it after the MorganaXProc libraries), Saxon connector, and other libraries that are part of MorganaXProc.

   ```winbatch
   set SAXON_CP=C:\morganaxproc\MorganaXProc-IIIee.jar;C:\morganaxproc\MorganaXProc-IIIee_lib\Saxon12-3Connector.jar;C:\morganaxproc\MorganaXProc-IIIee_lib\*;C:\saxon\saxon-he-12.10.jar
   ```

   Do not use quotation marks around the path in either variable, even if the directory path includes spaces, such as `C:\Program Files\Saxon\`.

   You can check that the environment variable is set with:

   ```winbatch
   set SAXON_
   ```

   ```console
   C:\>set SAXON_
   SAXON_CP=C:\saxon\saxon-he-12.9.jar
   ```

   `SAXON_CP` has precedence over `SAXON_HOME`.

   If you want to make the change permanent, set the environment variable in System Control Panel (or [`setx` command](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/setx)).

3. Test the batch script with this command:

   ```winbatch
   C:\xspec\bin\xspec.bat -h
   ```

   The output should be the following usage summary:

   ```console
   Usage: xspec [-t|-q|-s|-p|-c|-j|-catalog file|-processor val|-e|-h] file

     file           the XSpec document
     -t             test an XSLT stylesheet (the default)
     -q             test an XQuery module (mutually exclusive with -t, -s, and -p)
     -s             test a Schematron schema (mutually exclusive with -t, -q, and -p)
     -p             test an XProc step (mutually exclusive with -t, -q, and -s)
     -c             output test coverage report (XSLT only)
     -j             output JUnit report
     -catalog file  use XML Catalog file to locate resources
     -processor val use xmlcalabash or morganaxproc for XProc
     -e             treat failed tests as error
     -h             display this help message
   ```

Congratulations! You have successfully installed XSpec!

To make the XSpec script more portable and invoke it from anywhere, add `C:\xspec\bin` to your system path. To move `xspec.bat` out of the XSpec installation directory, you must set the environment variable `XSPEC_HOME` to the location where XSpec is stored.
