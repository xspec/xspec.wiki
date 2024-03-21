Schematron is a standard that has multiple implementations. XSpec includes a Schematron implementation as part of the XSpec package.

- Through v2.3.2, XSpec includes the skeleton implementation.
- _Upcoming XSpec v3.0 feature_: XSpec will include the [SchXslt](https://github.com/schxslt/schxslt) implementation instead of the skeleton implementation.

This page describes how you can make XSpec use certain implementations of Schematron other than the built-in one.

## Using SchXslt with XSpec v2.3.2 and earlier

### Command line

If you are running XSpec on the command line:

1. Set three environment variables, as follows. The URLs assume you want to use version 1.9.5 of SchXslt.
```console
C:\test>set "SCHEMATRON_XSLT_INCLUDE=https://github.com/schxslt/schxslt/raw/v1.9.5/core/src/main/resources/xslt/2.0/include.xsl"

C:\test>set "SCHEMATRON_XSLT_EXPAND=https://github.com/schxslt/schxslt/raw/v1.9.5/core/src/main/resources/xslt/2.0/expand.xsl"

C:\test>set "SCHEMATRON_XSLT_COMPILE=https://github.com/schxslt/schxslt/raw/v1.9.5/core/src/main/resources/xslt/2.0/compile-for-svrl.xsl"
```

2. Run the XSpec tests as usual.

### Ant

If you are running XSpec via Ant:

1. Download a version-specific `schxslt-...-xslt-only.zip` package from the [SchXslt release page](https://github.com/schxslt/schxslt/releases) and extract it into an empty directory.

2. In your `ant` command, specify the three Ant properties with `xspec.schematron.preprocessor.` in their names, as follows. The syntax assumes you downloaded version 1.9.5 to a directory named `C:\schxslt-1.9.5-xslt-only\`.

```console
C:\test>ant -buildfile "...\build.xml" -lib "...\saxon-he-12.4.jar" -Dtest.type=s -Dxspec.xml="...\my-test.xspec" -Dxspec.schematron.preprocessor.step1="C:\schxslt-1.9.5-xslt-only\schxslt-1.9.5\2.0\include.xsl" -Dxspec.schematron.preprocessor.step2="C:\schxslt-1.9.5-xslt-only\schxslt-1.9.5\2.0\expand.xsl" -Dxspec.schematron.preprocessor.step3="C:\schxslt-1.9.5-xslt-only\schxslt-1.9.5\2.0\compile-for-svrl.xsl"
```

### "Run XSpec Test" transformation scenario in Oxygen

If you are running XSpec using the **Run XSpec Test** transformation scenario:

1. Download a version-specific `schxslt-...-xslt-only.zip` package from the [SchXslt release page](https://github.com/schxslt/schxslt/releases) and extract it into an empty directory.

2. Clone the Oxygen transformation scenario. On the **Options** tab, set the transformation scenario dialog's **Additional Ant arguments** field to a value like the following. The value below assumes you downloaded version 1.9.5 to a directory named `C:\schxslt-1.9.5-xslt-only\`.
```
-Dxspec.schematron.preprocessor.step1="C:\schxslt-1.9.5-xslt-only\schxslt-1.9.5\2.0\include.xsl" -Dxspec.schematron.preprocessor.step2="C:\schxslt-1.9.5-xslt-only\schxslt-1.9.5\2.0\expand.xsl" -Dxspec.schematron.preprocessor.step3="C:\schxslt-1.9.5-xslt-only\schxslt-1.9.5\2.0\compile-for-svrl.xsl"
```

3. Run your XSpec test with the cloned transformation scenario instead of the original one.