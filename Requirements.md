## Java

XSpec requires a Java Runtime Environment.

The latest XSpec code is tested on Java 17 and 21. Testing in this repo uses the Eclipse Temurin distributions of OpenJDK.

## Saxon

XSpec requires the Saxon XSLT processor running on Java.

Saxon can be downloaded from:

- [Saxon HE](https://github.com/Saxonica/Saxon-HE/) (open source)
- [Saxon PE/EE](https://www.saxonica.com/download/download_page.xml) (commercial products)

XSpec is tested on Saxon 12 and 11. Only Saxon 12 is recommended, however.

### Saxon 11 is deprecated

Saxon 11 is being actively maintained, but the vendor recommends version 12 as "the most stable and reliable release for production use" ([link](https://www.saxonica.com/products/latest.xml)).

## XQuery processor

Testing XQuery requires an XQuery 3.1 processor. XSpec is tested with the following XQuery processors:

- [Saxon](Getting-Started-with-XSpec-and-XQuery)
- [BaseX 12](Running-with-BaseX)

## Schematron implementation

Testing Schematron requires a Schematron implementation. XSpec already includes the SchXslt (_Upcoming v4_: SchXslt2 instead of SchXslt) and XQS implementations of Schematron as part of the XSpec package.

Testing Schematron via XQS requires the BaseX XQuery processor. The mechanism depends on how you launch XSpec:

- (_XSpec v3.3 or later_) XProc 3: Include the [optional BaseX step](https://github.com/xspec/xspec/wiki/Running-with-XProc#setup) in your XProc setup.
- (_XSpec v3.4 or later_) `xspec.bat` or `xspec.sh` script: Install [BaseX](https://basex.org/) locally. Set the `BASEX_JAR` environment variable to the path to your installed `BaseX.jar` file before you run the script.
- (_XSpec v3.4 or later_) Ant or the **Run XSpec Test** Oxygen transformation scenario: Install [BaseX](https://basex.org/) locally. Set the `xspec.basex.classpath` Ant property to the path to your installed `BaseX.jar`.

XSpec is tested with SchXslt 1.10.1  (_Upcoming in XSpec v4_: SchXslt2 1.10.3) and XQS 1.1.5.

