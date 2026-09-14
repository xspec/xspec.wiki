The following environment variables can be used to configure `xspec.bat` and `xspec.sh`.

| Environment Variable      | Description                                                                                                                                                                                                 |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SAXON_CP`                | Full classpath containing Saxon and possibly other dependencies.[¹](#Footnotes) If testing XSLT, XQuery, or Schematron, use the Saxon jar file. If testing XProc, use the XML Calabash 3 jar file (**new in v4.0**) or the full classpath for invoking MorganaXProc-IIIee (**new in v4.1**). The MorganaXProc classpath includes the main jar file, Saxon (for version 12, list it after the MorganaXProc libraries), Saxon connector, and other libraries that are part of MorganaXProc. |
| `SAXON_HOME`              | Location of a folder containing the Saxon jar file.[¹](#Footnotes)                                              |
| `TEST_DIR`                | Location for XSpec to save reports and temporary files. Defaults to `xspec` folder relative to the XSpec test file.                                                                                         |
| `XSPEC_HOME`              | Location of the XSpec installation. Defaults to the parent of the folder containing `xspec.bat` or `xspec.sh`. If you move `xspec.bat` or `xspec.sh` you may have to define this environment variable.                     |
| `XSPEC_HTML_REPORT_THEME` | (**New in v3.2**) Color palette for HTML report, such as `blackwhite` (black on white), `whiteblack` (white on black), or `classic` (earlier green/pink design). Defaults to `blackwhite`.              |
| `XMLCALABASH_CONFIG`      | (**New in v4.0**) XML Calabash 3 configuration file used when testing XProc. The value must be a URI, using forward slashes. Note: The configuration file cannot contain any Saxon options - specify these using the `SAXON_CUSTOM_OPTIONS` environment variable. |
| `MORGANAXPROC_CONFIG`     | (**New in v4.1**) MorganaXProc-IIIee configuration file used when testing XProc. The value is a URI or file path. If you use this variable and are testing steps that use `p:xslt` or `p:xquery`, it is recommended that you include the `xslt-connector` or `xquery-connector` element, respectively, in your configuration file. |
| `MORGANAXPROC_INIT`         | (**New in v4.1**) `saxon12-3`, `saxon13`, or fully qualified class name of any supported initializer by which MorganaXProc registers step functions. The value must align with the Saxon version listed in `SAXON_CP`. |
| `XPROC_PROCESSOR`         | (**New in v4.1**) `morganaxproc` or `xmlcalabash`. Can be overridden by `-processor morganaxproc` or `-processor xmlcalabash` in the command. |
| `SCHXSLT2_TRANSPILER`[²](#Footnotes) | (**New in v4.0**) Location of the SchXslt2 `transpile.xsl` stylesheet to use instead of the one packaged with XSpec. |
| `SCHEMATRON_XSLT_INCLUDE`[²](#Footnotes) | (**Deprecated as of v4.0**) File path of an XSLT for the 1st step of compiling a Schematron schema with SchXslt. Use this property only if you want to use SchXslt instead of SchXslt2. |
| `SCHEMATRON_XSLT_EXPAND`[²](#Footnotes) | (**Deprecated as of v4.0**) File path of an XSLT for the 2nd step of compiling a Schematron schema with SchXslt. Use this property only if you want to use SchXslt instead of SchXslt2. |
| `SCHEMATRON_XSLT_COMPILE`[²](#Footnotes) | (**Deprecated as of v4.0**) File path of an XSLT for the 3rd step of compiling a Schematron schema with SchXslt. Use this property only if you want to use SchXslt instead of SchXslt2. |
| `XQS_HOME_URI`            | (**New in v3.4**) Absolute URI of XQS installation, ending with final slash. The default is the built-in `lib/xqs/`.                                                                                        |
| `BASEX_JAR`               | (**New in v3.4**) Location of BaseX installation's `BaseX.jar` file. Required when running a test for Schematron via XQS.                                                                                        |
| `XML_CATALOG`             | Location of [XML Catalog](XML-Catalog-Support) files.                                                                                                                                                       |
| `SAXON_CUSTOM_OPTIONS`    | Command-line arguments passed to Saxon. For example, `-expand:off -val:lax`. This variable takes effect only when running the test. It has no effect when compiling the test or formatting the test result. |

### Footnotes

1. Either `SAXON_CP` or `SAXON_HOME` must be provided. `SAXON_CP` has precedence over `SAXON_HOME`.
2. `SCHXSLT2_TRANSPILER` cannot be used when `SCHEMATRON_XSLT_*` are set, and vice versa.
