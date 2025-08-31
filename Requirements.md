## Java

XSpec requires a Java Runtime Environment.

XSpec is tested on Java 8 and 17, where 17 is recommended. Testing in this repo uses the Eclipse Temurin distributions of OpenJDK, except that the latest macOS version with Java 8 uses the BellSoft Liberica distribution because Temurin is not available for that configuration.

## Saxon

XSpec requires the Saxon XSLT processor running on Java.

Saxon can be downloaded from:

- [Saxon HE](https://github.com/Saxonica/Saxon-HE/) (open source)
- [Saxon PE/EE](https://www.saxonica.com/download/download_page.xml) (commercial products)

XSpec is tested on Saxon 12, 11, and 10. Only Saxon 12 is recommended, however.

### Saxon 10 and 11 are deprecated

Saxon 10 is not being actively maintained and is not recommended for use with XSpec.

Saxon 11 is being actively maintained, but the vendor recommends version 12 as "the most stable and reliable release for production use" ([link](https://www.saxonica.com/products/latest.xml)).

## XQuery processor

Testing XQuery requires an XQuery 3.1 processor. XSpec is tested with the following XQuery processors:

- [Saxon](Getting-Started-with-XSpec-and-XQuery)
- [BaseX 12](Running-with-BaseX)

## Schematron implementation

Testing Schematron requires a Schematron implementation. XSpec already includes the SchXslt implementation of Schematron as part of the XSpec package.

XSpec is tested with SchXslt 1.10.