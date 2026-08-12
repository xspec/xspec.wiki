## Requirements

Make sure [requirements](requirements) are complete.

## Installation

1. Extract [the source code archive file](https://github.com/xspec/xspec/archive/main.zip) of the latest `main` branch, or alternatively clone the `main` branch of XSpec from GitHub:

   ```bash
   git clone https://github.com/xspec/xspec.git
   ```

   For this installation XSpec is assumed to be extracted or cloned to `~/xspec`.

2. Set up the Saxon environment variable. You can either set `SAXON_CP` to the full classpath containing the jar file.

   If testing XSLT, XQuery or Schematron, use the Saxon jar file:

   ```bash
   export SAXON_CP=~/saxon/saxon-he-12.8.jar
   ```

   If testing XProc use the XML Calabash 3 jar file:

   ```bash
   export SAXON_CP=~/xmlcalabash/xmlcalabash-app-3.0.45.jar
   ```

   Alternatively, if testing XSLT, XQuery or Schematron, set `SAXON_HOME` to the directory which contains the Saxon jar file:

   ```bash
   export SAXON_HOME=~/saxon
   ```

   You can check that the environment variable is set with:

   ```bash
   echo $SAXON_CP
   ```

   `SAXON_CP` has precedence over `SAXON_HOME`.

    If you want to make the change permanent, set the environment variable in your shell profile (e.g. `~/.bashrc` or `~/.bash_profile`).

3. Open a terminal, navigate to `~/xspec`, make sure that the file `bin/xspec.sh` is executable, and test the shell script with this command:

   ```bash
   bin/xspec.sh -h
   ```

   The output should be the following usage summary:

   ```console
   Usage: xspec [-t|-q|-s|-p|-c|-j|-catalog file|-e|-h] file

     file           the XSpec document
     -t             test an XSLT stylesheet (the default)
     -q             test an XQuery module (mutually exclusive with -t, -s, and -p)
     -s             test a Schematron schema (mutually exclusive with -t, -q, and -p)
     -p             test an XProc step (mutually exclusive with -t, -q, and -s)
     -c             output test coverage report (XSLT only)
     -j             output JUnit report
     -catalog file  use XML Catalog file to locate resources
     -e             treat failed tests as error
     -h             display this help message
   ```

Congratulations! You have successfully installed XSpec!

To make the XSpec script more portable and invoke it from anywhere, add a script invoking `xspec.sh` in `/usr/bin`. To move `xspec.sh` out of the XSpec installation directory, you must set the environment variable `XSPEC_HOME` to the location where XSpec is stored.
