# General
Testing with XSpec has 3 parts, which are:
- the type of code to be tested (XSLT, XQuery, Schematron, XProc)
- the processor used to execute the test code (Saxon, BaseX, SchXslt2, XQS, XML Calabash 3)
- the tool used to launch the test (Command scripts `xspec.bat`/`xspec.sh`, Ant, XML Calabash 3) 

The allowed combinations are shown in the following table:

| Test       | Processor      | Cmd Script | Ant | XML Calabash 3 |
| -----      | ----           | ---------- | --- | -------------- |
| XSLT       | Saxon          | Yes        | Yes | Yes            |
| XQuery     | Saxon          | Yes        | Yes | Yes            |
| XQuery     | BaseX          | No         | No  | Yes            |
| Schematron | SchXslt2       | Yes        | Yes | Yes (**upcoming in v4.1**) |
| Schematron | XQS            | Yes        | Yes | Yes            |
| XProc      | XML Calabash 3 | Yes        | Yes | Yes            |

# Common Requirements
## Java
XSpec requires a Java Runtime Environment with a minimum version of 17. 

## Saxon
XSpec requires the Saxon processor running on Java.

**Note**: if running tests with XML Calabash 3 Saxon doesn't need to be installed separately because there is a version of Saxon included within the XML Calabash 3 package.

Saxon can be downloaded from:

- [Saxon HE](https://github.com/Saxonica/Saxon-HE/) (open source)
- [Saxon PE/EE](https://www.saxonica.com/download/download_page.xml) (commercial products)
XSpec is tested on Saxon 12 and 13. Only Saxon 12 is recommended, however.

### Saxon 11 is deprecated
Saxon 11 is being actively maintained, but the vendor recommends version 12 as "the most stable and reliable release for production use" ([link](https://www.saxonica.com/products/latest.xml)).

 
## Ant
[Ant](https://ant.apache.org/bindownload.cgi) is required if launching tests with Ant.

## XML Calabash 3
XSpec requires XML Calabash 3 when testing XProc, but it can also be used to run tests for XSLT, XQuery, Schematron and XProc.

From the [XML Calabash 3 release page](https://codeberg.org/xmlcalabash/xmlcalabash3/releases), find the latest release, download its `xmlcalabash-3.y.z.zip` file for that 3._y_._z_ release, and unzip it to a local path (e.g., `/tmp/xmlcalabash3` for Linux/macOS or `C:\xmlcalabash3` for Windows). Make sure you download the zip file because libraries are required (that is, using only the jar file won't work).


# Specific Test / Processor Requirements
Additional requirements for specific combinations are listed below: 
- [XQuery with BaseX Processor](Requirements#XQuery-with-BaseX-Processor)
- [Schematron with XQS Processor](Requirements#Schematron-with-XQS-Processor)

## XQuery with BaseX Processor
This is supported only when launching with XML Calabash 3 and requires the XML Calabash 3 BaseX extension.
  - Download the same version of [`basex-3.y.z.zip`](https://codeberg.org/xmlcalabash/xmlcalabash3/releases) as XML Calabash 3 and unzip it
  - From the extra directory of this archive, copy the individual `*.jar` files directly into the corresponding extra subdirectory of your XML Calabash 3 installation
   - If using XML Calabash 3.0.50, or later, install [BaseX](https://basex.org/) locally (XML Calabash no longer delivers it from 3.0.50).

## Schematron with XQS Processor
The XQS processor is part of the XSpec package.

Running the test requires [BaseX](https://basex.org/), which needs to be installed locally. Other details depend on how you run the XSpec test:

- _(XSpec v3.3 or later)_ XProc 3
  - Requires the XML Calabash 3 BaseX extension.
  - Follow the instructions in [XQuery with BaseX Processor above](Requirements#XQuery-with-BaseX-Processor) to install it.
- _(XSpec v3.4 or later)_ `xspec.bat` or `xspec.sh` script
  - Set the `BASEX_JAR` environment variable to the path to your installed `BaseX.jar` file before you run the script.
- _(XSpec v3.4 or later)_ Ant or the Run XSpec Test Oxygen transformation scenario
  - Set the `xspec.basex.classpath` Ant property to the path to your installed `BaseX.jar`.

# XSpec internal testing
XSpec is tested with:
- [Java](https://adoptium.net/en-GB/temurin/releases) 17 and 21, using the Eclipse Temurin distributions of OpenJDK
- [Saxon](https://www.saxonica.com/download/java.xml) 12 and 13. Only Saxon 12 is recommended, however.
- [Ant](https://ant.apache.org/bindownload.cgi) 1.10.14
- [XML Calabash 3](https://codeberg.org/xmlcalabash/xmlcalabash3) and the BaseX extension: latest or near-latest released version
- [BaseX](https://basex.org/): latest released version
- [SchXslt2](https://codeberg.org/SchXslt/schxslt2): latest released version
- [XQS](https://github.com/AndrewSales/XQS): latest released version
- [MorganaXProc-IIIee](https://xml-project.com/morganaxproc-iiiee.html) for testing XProc steps: latest released version