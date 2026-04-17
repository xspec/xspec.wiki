Schematron is a standard that has multiple implementations. XSpec includes a Schematron implementation as part of the XSpec package.

- Through v2.3.2, XSpec includes the skeleton implementation.
- Starting in v3.0.3, XSpec includes the [SchXslt](https://codeberg.org/SchXslt/schxslt) implementation instead of the skeleton implementation. Tests run with SchXslt when you launch XSpec using Ant or the shell/batch scripts.
- Starting in v3.3.1, XSpec includes the [XQS](https://github.com/AndrewSales/XQS) implementation in addition to SchXslt. Tests run with XQS when you launch XSpec using the XProc 3 pipeline named `run-schematron-xqs.xpl`; see separate [instructions](https://github.com/xspec/xspec/wiki/Running-with-XProc#xspec-test-for-schematron-with-xproc-3-and-xqs-implementation-of-schematron).
- Starting in v4.0 (upcoming), XSpec includes the [SchXslt2](https://codeberg.org/SchXslt/schxslt2/) implementation but not SchXslt.

This page describes how you can make XSpec use certain implementations of Schematron other than the built-in one.

* [Using SchXslt with XSpec v2.3.2 and earlier](#using-schxslt-with-xspec-v232-and-earlier-or-v40-onward)
* [Using a different SchXslt version with XSpec v3.0](#using-a-different-schxslt-version-with-xspec-v30)
* [Using a different XQS version with XSpec v3.3](#using-a-different-xqs-version-with-xspec-v33)
* [Using skeleton implementation with XSpec v3.0 (not supported)](#using-skeleton-implementation-with-xspec-v30-not-supported)

## Using SchXslt with XSpec v2.3.2 and earlier, or v4.0 onward

### Command line

If you are running XSpec on the command line:

1. Set three environment variables, as follows. The URLs assume you want to use version 1.9.5 of SchXslt.
```console
C:\test>set "SCHEMATRON_XSLT_INCLUDE=https://codeberg.org/SchXslt/schxslt/raw/tag/v1.9.5/core/src/main/resources/xslt/2.0/include.xsl"

C:\test>set "SCHEMATRON_XSLT_EXPAND=https://codeberg.org/SchXslt/schxslt/raw/tag/v1.9.5/core/src/main/resources/xslt/2.0/expand.xsl"

C:\test>set "SCHEMATRON_XSLT_COMPILE=https://codeberg.org/SchXslt/schxslt/raw/tag/v1.9.5/core/src/main/resources/xslt/2.0/compile-for-svrl.xsl"
```

2. Run the XSpec tests as usual.

### Ant

If you are running XSpec via Ant:

1. Download a version-specific `schxslt-...-xslt-only.zip` package from the [SchXslt release page](https://codeberg.org/SchXslt/schxslt/releases) and extract it into an empty directory.

2. In your `ant` command, specify the three Ant properties with `xspec.schematron.preprocessor.` in their names, as follows. The syntax assumes you downloaded version 1.9.5 to a directory named `C:\schxslt-1.9.5-xslt-only\`.

```console
C:\test>ant -buildfile "...\build.xml" -lib "...\saxon-he-12.4.jar" -Dtest.type=s -Dxspec.xml="...\my-test.xspec" -Dxspec.schematron.preprocessor.step1="C:\schxslt-1.9.5-xslt-only\schxslt-1.9.5\2.0\include.xsl" -Dxspec.schematron.preprocessor.step2="C:\schxslt-1.9.5-xslt-only\schxslt-1.9.5\2.0\expand.xsl" -Dxspec.schematron.preprocessor.step3="C:\schxslt-1.9.5-xslt-only\schxslt-1.9.5\2.0\compile-for-svrl.xsl"
```

### "Run XSpec Test" transformation scenario in Oxygen

If you are running XSpec using the **Run XSpec Test** transformation scenario:

1. Download a version-specific `schxslt-...-xslt-only.zip` package from the [SchXslt release page](https://codeberg.org/SchXslt/schxslt/releases) and extract it into an empty directory.

2. Clone the Oxygen transformation scenario. On the **Options** tab, set the transformation scenario dialog's **Additional Ant arguments** field to a value like the following. The value below assumes you downloaded version 1.9.5 to a directory named `C:\schxslt-1.9.5-xslt-only\`.
```
-Dxspec.schematron.preprocessor.step1="C:\schxslt-1.9.5-xslt-only\schxslt-1.9.5\2.0\include.xsl" -Dxspec.schematron.preprocessor.step2="C:\schxslt-1.9.5-xslt-only\schxslt-1.9.5\2.0\expand.xsl" -Dxspec.schematron.preprocessor.step3="C:\schxslt-1.9.5-xslt-only\schxslt-1.9.5\2.0\compile-for-svrl.xsl"
```

3. Run your XSpec test with the cloned transformation scenario instead of the original one.

## Using a different SchXslt version with XSpec v3.0

Follow the instructions [above](#using-schxslt-with-xspec-v232-and-earlier), using your preferred version of SchXslt.

This repository generally tests XSpec against the latest SchXslt version and does not guarantee compatibility with other SchXslt versions. However, if SchXslt releases a newer version before the next XSpec version is released, the instructions can help you use the latest SchXslt in your work.

## Using a different XQS version with XSpec v3.3

1. Download a version-specific **Source code** package from the [XQS release page](https://github.com/AndrewSales/XQS/releases) and extract it into an empty directory.

2. In your command, specify the `xqs-home` XProc option, where the value is the directory location from step 1. For instance, the Windows syntax below assumes you downloaded version 1.1.0 to a directory named `C:\xqs-1.1.0\`.

```winbatch
   java -cp "C:\xmlcalabash3\xmlcalabash-app-3.0.15.jar;C:\xmlcalabash3\extra\*" ^
        com.xmlcalabash.app.Main ^
        --config:src/xproc3/schematron-xqs/xmlcalabash3-config.xml ^
        --input:source=test/xqs/schematron-for-xqs-expect.xspec ^
        --output:result=test/xqs/schematron-for-xqs-expect-result.html ^
        src/xproc3/schematron-xqs/run-schematron-xqs.xpl ^
        xspec-home=file:///C:/xspec/ ^
        xqs-home=file:///C:/xqs-1.1.0/
```

This repository generally tests XSpec against the latest XQS version and does not guarantee compatibility with other XQS versions. However, if XQS releases a newer version before the next XSpec version is released, the instructions can help you use the latest XQS in your work.

## Using skeleton implementation with XSpec v3.0 (not supported)

Using the skeleton implementation with XSpec v3.0 is neither recommended nor supported. However, this procedure is offered in case you need to use the skeleton implementation during troubleshooting or to match other parts of your tool chain that still use the skeleton implementation.

1. Download the skeleton implementation from https://github.com/Schematron/schematron/tree/2020-10-01/trunk/schematron/code and place it in an empty directory.

2. Modify step 2 of the Ant or Oxygen instructions [above](#using-schxslt-with-xspec-v232-and-earlier), using the following values for the Ant properties. The paths assume you placed the skeleton implementation files in `C:\iso-schematron\`.
```
-Dxspec.schematron.preprocessor.step1="C:\iso-schematron\iso_dsdl_include.xsl" -Dxspec.schematron.preprocessor.step2="C:\iso-schematron\iso_abstract_expand.xsl" -Dxspec.schematron.preprocessor.step3="C:\iso-schematron\iso_svrl_for_xslt2.xsl" 
```
