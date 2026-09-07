## Introduction

[XProc](https://xproc.org/) is a language to define XML pipelines. It is a [W3C recommendation](https://www.w3.org/TR/xproc/) and there are several [XProc implementations](https://xproc.org/processors.html). In order to run XSpec tests with XProc, you must install an XProc implementation. Except the section about [testing XProc using MorganaXProc-IIIee](#xspec-test-for-xproc-with-xproc-3-and-morganaxproc-iiiee-xproc-processor), this page describes using XML Calabash as the XProc implementation.

## Run an XSpec test with XProc version 3
XSpec tests use the following XProc pipelines:

| Test for...  | Pipeline |
| ------------ | -------- |
| XSLT | [`src/xproc3/run-xslt.xpl`](https://github.com/xspec/xspec/blob/main/src/xproc3/run-xslt.xpl) |
| XQuery | [`src/xproc3/run-xquery.xpl`](https://github.com/xspec/xspec/blob/main/src/xproc3/run-xquery.xpl) |
| Schematron with XSLT-based query binding | [`src/xproc3/run-schematron.xpl`](https://github.com/xspec/xspec/blob/main/src/xproc3/run-schematron.xpl) |
| Schematron with XQuery-based query binding (via XQS implementation) | [`src/xproc3/schematron-xqs/run-schematron-xqs.xpl`](https://github.com/xspec/xspec/blob/main/src/xproc3/schematron-xqs/run-schematron-xqs.xpl) |
| XProc | [`src/xproc3/xproc-testing/run-xproc.xpl`](https://github.com/xspec/xspec/blob/main/src/xproc3/xproc-testing/run-xproc.xpl) |

These instructions use [XML Calabash 3](https://www.xmlcalabash.com/) with the XProc harness (for XSLT, XQuery, Schematron, or XProc). XML Calabash is [configurable](https://docs.xmlcalabash.com/userguide/current/configuration.html#cc.xquery-processor) to run XQuery code with Saxon (default), BaseX, eXist-db, or Elemental.

### Setup Using XML Calabash

1. From the [XML Calabash 3 release page](https://codeberg.org/xmlcalabash/xmlcalabash3/releases), find the latest release, download its `xmlcalabash-3.y.z.zip` file for that 3._y_._z_ release, and unzip it to a local path (e.g., `/tmp/xmlcalabash3` for Linux/macOS or `C:\xmlcalabash3` for Windows). Make sure you download the zip file because libraries are required (that is, using only the jar file won't work). XML Calabash version 3.0.51 is used here.

1. (Optional) If you want to run an XSpec test for XQuery using BaseX as the XQuery processor, or if you want to run an XSpec test for Schematron with XQS as the Schematron implementation, then also:
   - download `basex-3.y.z.zip` and unzip it. From the `extra` directory of this archive, copy the individual `*.jar` files directly into the corresponding `extra` subdirectory of your installation from step 1.
   - install [BaseX](https://basex.org/) locally e.g. `/tmp/basex/basex.jar` or `C:\basex\basex.jar`

1. Make sure Java 17 or later is installed, e.g.:

   ```
   java -version
   ```

1. Make sure XSpec v3.3 or later is available in a local path (e.g., `/tmp/xspec` for Linux/macOS or `C:\xspec` for Windows).

_Note about Saxon version:_ Saxon is one of the dependencies that XML Calabash 3 includes in its ZIP-file, and the procedures here use the bundled Saxon instead of one you might have installed separately on your system.

### XML Calabash 3 Options
XML Calabash 3 run options can be used to specify configuration options that are used when running XSpec tests. The main ones of interest for XSpec users are:

| Name | Description |
| ---- | ----------- |
| `--configuration` | Identifies a configuration file which can include Saxon settings. |
| `--line-numbering` | Preserves line numbers in parsed documents, which may mean that line numbers appear in XSpec results. |
| `--catalog`[¹](#Footnotes) | Identifies a single XML catalog file. The option can be specified multiple times if there are multiple XML catalog files. |

### Ports and Options
The XProc ports are listed below:
| Name   | Type   | Description |
| ----   | ----   | ----------- |
| `source` | input  | Name of XSpec test file. **Required**. |
| `result` | output | File path of the test result HTML. **Required**. |
| `junit`  | output | File path of the test result JUnit XML. **Optional**. |
 

The XProc options for XSpec are listed below.

| Name | Description |
| ---- | ----------- |
| `xspec-home`[¹](#Footnotes) | Location of the XSpec installation. This must use forward slashes, even on Windows, and must end in a forward slash e.g., `c:/xspec/`. Either this, or a XML catalog, must be specified. |
| `force-focus` | The value `#none` (case sensitive) removes focus from all the scenarios. Optional. |
| `html-report-theme` | Color palette for HTML report, such as `blackwhite` (black on white), `whiteblack` (white on black), or classic (earlier green/pink design). Defaults to `blackwhite`. |
| `inline-css` | If `'true'`, the HTML report embeds CSS. Use `'true'` when serializing to a file that you want to be self-contained. If `'false'`, the HTML report links to external CSS files. Use `'false'` when you are processing the unserialized document within XProc or want a smaller file. Defaults to `'true'`. |
| `junit-enabled` | Whether to output a JUnit report. Values are `'true'` and `'false'`. Defaults to `'false'`. The report is output on the `junit` port. |

### Running a Pipeline from the Command Line

- [XSpec test for XSLT with XProc 3](#xspec-test-for-xslt-with-xproc-3)
- [XSpec test for XQuery with XProc 3](#xspec-test-for-xquery-with-xproc-3)
- [XSpec test for XQuery with XProc 3 and BaseX XQuery processor](#xspec-test-for-xquery-with-xproc-3-and-basex-xquery-processor)
- [XSpec test for Schematron with XProc 3 and XSLT-based implementation of Schematron](#xspec-test-for-schematron-with-xproc-3-and-xslt-based-implementation-of-schematron)
- [XSpec test for Schematron with XProc 3 and XQS implementation of Schematron](#xspec-test-for-schematron-with-xproc-3-and-xqs-implementation-of-schematron)
- [XSpec test for XProc with XProc 3 and XML Calabash XProc processor](#xspec-test-for-xproc-with-xproc-3-and-xml-calabash-xproc-processor)
- [XSpec test for XProc with XProc 3 and MorganaXProc-IIIee XProc processor](#xspec-test-for-xproc-with-xproc-3-and-morganaxproc-iiiee-xproc-processor)

###  XSpec test for XSLT with XProc 3

After completing the setup, do the following:

1. Navigate to your XSpec directory (not essential but simplifies the relative paths in the sample command below).

1. Run an XSpec test for XSLT as follows:

   For Linux/macOS:

   ```bash
   java -jar /tmp/xmlcalabash3/xmlcalabash-app-3.0.51.jar \
        --input:source=tutorial/escape-for-regex.xspec \
        --output:result=tutorial/escape-for-regex-result.html \
        src/xproc3/run-xslt.xpl \
        xspec-home=file:/tmp/xspec/
   ```

   For Windows:

   ```winbatch
   java -jar C:\xmlcalabash3\xmlcalabash-app-3.0.51.jar ^
        --input:source=tutorial/escape-for-regex.xspec ^
        --output:result=tutorial/escape-for-regex-result.html ^
        src/xproc3/run-xslt.xpl ^
        xspec-home=file:///C:/xspec/
   ```

   where:

   - `-jar` is the XML Calabash jar file
   - `--input:source` is the input port with the XSpec test to be executed
   - `--output:result` is the output port where the HTML report will be stored
   - `run-xslt.xpl` is the XProc 3 harness for XSLT
   - `xspec-home` is the absolute URI of the XSpec installation

   Output:

   ```console
   XSpec v3.3.1
   Checking for deprecated Saxon versions: Passed
   Testing with SAXON HE 12.9
   No escaping
   Must not be escaped at all
   Test simple patterns
   ..When encountering parentheses
   escape them.
   ..When encountering a whitespace character class
   escape the backslash
   result should have one more character than source
   When processing a list of phrases
   All phrase elements should remain
   Strings should be escaped and status attributes should be added
         FAILED
   passed: 5 / pending: 0 / failed: 1 / total: 6
   ```

   The HTML report file is created in the location specified by `--output:result`.

### XSpec test for XQuery with XProc 3

After completing the setup, do the following:

1. Navigate to your XSpec directory (not essential but simplifies the relative paths in the sample command below).

1. Run an XSpec test for XQuery as follows:

   For Linux/macOS:

   ```bash
   java -jar /tmp/xmlcalabash3/xmlcalabash-app-3.0.51.jar \
        --input:source=tutorial/xquery-tutorial.xspec \
        --output:result=tutorial/xquery-tutorial-result.html \
        src/xproc3/run-xquery.xpl \
        xspec-home=file:/tmp/xspec/
   ```

   For Windows:

   ```winbatch
   java -jar C:\xmlcalabash3\xmlcalabash-app-3.0.51.jar ^
        --input:source=tutorial/xquery-tutorial.xspec ^
        --output:result=tutorial/xquery-tutorial-result.html ^
        src/xproc3/run-xquery.xpl ^
        xspec-home=file:///C:/xspec/
   ```

   where:

   - `-jar` is the XML Calabash jar file
   - `--input:source` is the input port with the XSpec test to be executed
   - `--output:result` is the output port where the HTML report will be stored
   - `run-xquery.xpl` is the XProc 3 harness for XQuery
   - `xspec-home` is the absolute URI of the XSpec installation

   Output:

   ```console
   XSpec v3.3.1
   Checking for deprecated Saxon versions: Passed
   passed: 1 / pending: 0 / failed: 0 / total: 1
   ```

   The HTML report file is created in the location specified by `--output:result`.

### XSpec test for XQuery with XProc 3 and BaseX XQuery processor

To run the same test with BaseX instead of Saxon as the XQuery processor, first complete the setup with the optional `basex-3.y.z.zip` download, plus the BaseX install if using XML Calabash 3.0.50 or later. Then, follow the steps in [XSpec test for XQuery with XProc 3](#xspec-test-for-xquery-with-xproc-3) but use this command instead:

For Linux/macOS:

```bash
java -cp "/tmp/xmlcalabash3/xmlcalabash-app-3.0.51.jar:/tmp/xmlcalabash3/extra/*:/tmp/basex/basex.jar" \
     com.xmlcalabash.app.Main --configuration:src/xproc3/schematron-xqs/xmlcalabash3-config.xml \
     --input:source=tutorial/xquery-tutorial.xspec \
     --output:result=tutorial/xquery-tutorial-result.html \
     src/xproc3/run-xquery.xpl \
     xspec-home=file:/tmp/xspec/
```

For Windows:

```winbatch
java -cp "C:\xmlcalabash3\xmlcalabash-app-3.0.51.jar;C:\xmlcalabash3\extra\*;C:\basex\basex.jar" ^
     com.xmlcalabash.app.Main --configuration:src/xproc3/schematron-xqs/xmlcalabash3-config.xml ^
     --input:source=tutorial/xquery-tutorial.xspec ^
     --output:result=tutorial/xquery-tutorial-result.html ^
     src/xproc3/run-xquery.xpl ^
     xspec-home=file:///C:/xspec/
```

### XSpec test for Schematron with XProc 3 and XSLT-based implementation of Schematron

_This subsection applies to the upcoming XSpec v4.1 release._

If your Schematron schema uses an XSLT-based `queryBinding`, the schema should be processed with an XSLT-based implementation of Schematron like SchXslt2. After completing the setup, do the following:

1. Navigate to your XSpec directory (not essential but simplifies the relative paths in the sample command below).

1. Run an XSpec test for Schematron with XSLT as follows:

   For Linux/macOS:

   ```bash
   java -jar /tmp/xmlcalabash3/xmlcalabash-app-3.0.51.jar \
        --input:source=tutorial/schematron/demo-01.xspec \
        --output:result=tutorial/schematron/demo-01-result.html \
        src/xproc3/run-schematron.xpl \
        xspec-home=file:/tmp/xspec/
   ```

   For Windows:

   ```winbatch
   java -jar C:\xmlcalabash3\xmlcalabash-app-3.0.51.jar ^
        --input:source=tutorial/schematron/demo-01.xspec ^
        --output:result=tutorial/schematron/demo-01-result.html ^
        src/xproc3/run-schematron.xpl ^
        xspec-home=file:///C:/xspec/
   ```

   where:

   - `-jar` is the XML Calabash jar file
   - `--input:source` is the input port with the XSpec test to be executed
   - `--output:result` is the output port where the HTML report will be stored
   - `run-schematron.xpl` is the XProc 3 harness for Schematron with XSLT
   - `xspec-home` is the absolute URI of the XSpec installation

   Output:

   ```console
   Creating Test Runner...
   XSpec v4.1.1
   Checking for deprecated Saxon versions: Passed

   Running Tests...
   Testing with SAXON HE 12.10
   demo-01
   ..article should have a title
   not assert a001
   ..section should have a title
   not assert a002 /article[1]/section[1]
   assert a002 /article[1]/section[2]

   Formatting Report...
   passed: 3 / pending: 0 / failed: 0 / total: 3
   ```

   The HTML report file is created in the location specified by `--output:result`.

### XSpec test for Schematron with XProc 3 and XQS implementation of Schematron

If your Schematron schema uses an XQuery-based `queryBinding`, the schema should be processed with an XQuery-based implementation of Schematron like XQS, instead of an XSLT-based implementation of Schematron like SchXslt2. To run an XSpec test for such a schema, first complete the setup with the optional `basex-3.y.z.zip` download, plus the BaseX install if using XML Calabash 3.0.50 or later. Then, do the following:

1. Navigate to your XSpec directory (not essential but simplifies the relative paths in the sample command below).

1. Run an XSpec test for Schematron with XQS as follows:

   For Linux/macOS:

   ```bash
   java -cp "/tmp/xmlcalabash3/xmlcalabash-app-3.0.51.jar:/tmp/xmlcalabash3/extra/*:/tmp/basex/basex.jar" \
        com.xmlcalabash.app.Main \
        --config:src/xproc3/schematron-xqs/xmlcalabash3-config.xml \
        --input:source=test/xqs/schematron-for-xqs-expect.xspec \
        --output:result=test/xqs/schematron-for-xqs-expect-result.html \
        src/xproc3/schematron-xqs/run-schematron-xqs.xpl \
        xspec-home=file:/tmp/xspec/
   ```

   For Windows:

   ```winbatch
   java -cp "C:\xmlcalabash3\xmlcalabash-app-3.0.51.jar;C:\xmlcalabash3\extra\*;C:\basex\basex.jar" ^
        com.xmlcalabash.app.Main ^
        --config:src/xproc3/schematron-xqs/xmlcalabash3-config.xml ^
        --input:source=test/xqs/schematron-for-xqs-expect.xspec ^
        --output:result=test/xqs/schematron-for-xqs-expect-result.html ^
        src/xproc3/schematron-xqs/run-schematron-xqs.xpl ^
        xspec-home=file:///C:/xspec/
   ```

   where:

   - `-cp` is the classpath for XML Calabash
   - `com.xmlcalabash.app.Main` is the entry point to XML Calabash
   - `--config` points to a configuration file that specifies BaseX as the XQuery processor
   - `--input:source` is the input port with the XSpec test to be executed
   - `--output:result` is the output port where the HTML report will be stored
   - `run-schematron-xqs.xpl` is the XProc 3 harness for Schematron via XQS
   - `xspec-home` is the absolute URI of the XSpec installation

   Output:

   ```console
   XSpec v3.3.1
   Checking for deprecated Saxon versions: Passed
   passed: 38 / pending: 0 / failed: 0 / total: 38
   ```

   The HTML report file is created in the location specified by `--output:result`.

### XSpec test for XProc with XProc 3 and XML Calabash XProc processor

_This subsection requires XSpec v4.0 or later._

After completing the setup, do the following:

1. Navigate to your XSpec directory (not essential but simplifies the relative paths in the sample command below).

1. Run an XSpec test for XProc as follows:

   For Linux/macOS:

   ```bash
   java -jar /tmp/xmlcalabash3/xmlcalabash-app-3.0.51.jar \
        --input:source=tutorial/xproc/xproc-testing-demo.xspec \
        --output:result=tutorial/xproc/xproc-testing-demo-result.html \
        src/xproc3/xproc-testing/run-xproc.xpl \
        xspec-home=file:/tmp/xspec/
   ```

   For Windows:

   ```winbatch
   java -jar C:\xmlcalabash3\xmlcalabash-app-3.0.51.jar ^
        --input:source=tutorial/xproc/xproc-testing-demo.xspec ^
        --output:result=tutorial/xproc/xproc-testing-demo-result.html ^
        src/xproc3/xproc-testing/run-xproc.xpl ^
        xspec-home=file:///C:/xspec/
   ```

   where:

   - `-jar` is the XML Calabash jar file
   - `--input:source` is the input port with the XSpec test to be executed
   - `--output:result` is the output port where the HTML report will be stored
   - `run-xproc.xpl` is the XProc 3 harness for XProc
   - `xspec-home` is the absolute URI of the XSpec installation

   Output:

   ```console
   Creating Test Runner...
   XSpec v4.1.1
   Checking for deprecated Saxon versions: Passed

   Running Tests...
   Testing with SAXON HE 12.10 and XML Calabash 3.0.51
   Executing eg:demo with a source document, a document having @xml:id, and a wrapper element name
   returns the document, wrapped and having the specified ID.
   The original document is also available at an output port
   and an incorrect expected result appears in the HTML report.
         FAILED

   Formatting Report...
   passed: 2 / pending: 0 / failed: 1 / total: 3
   ```

   The HTML report file is created in the location specified by `--output:result`.

### XSpec test for XProc with XProc 3 and MorganaXProc-IIIee XProc processor

_This subsection requires XSpec v4.1 or later. Also, note that MorganaXProc-IIIee requires a license._

#### Setup Using MorganaXProc-IIIee

1. If you don't have a license, go to [MorganaXProc-IIIee (extended edition)](https://xml-project.com/morganaxproc-iiiee.html) and follow instructions in the yellow box at the bottom. When you obtain a license, you will also gain access to the ZIP-file.

1. Download the ZIP-file, unzip it to a local path (e.g., `/tmp/morganaxproc` for Linux/macOS or `C:\morganaxproc` for Windows), and follow the license installation instructions.

1. Make sure Java 17 or later is installed, e.g.:

   ```
   java -version
   ```

1. Make sure XSpec v4.1 or later is available in a local path (e.g., `/tmp/xspec` for Linux/macOS or `C:\xspec` for Windows).

1. Make sure Saxon is available in a local path (e.g., `/tmp/saxon` for Linux/macOS or `C:\saxon` for Windows).


#### Running a Test

After completing the setup, do the following:

1. Navigate to your XSpec directory (not essential but simplifies the relative paths in the sample command below).

1. Run an XSpec test for XProc as follows:

   For Linux/macOS, using Saxon 12.10:

   ```bash
   java -cp /tmp/morganaxproc/MorganaXProc-IIIee.jar:/tmp/morganaxproc/MorganaXProc-IIIee_lib/Saxon12-3Connector.jar:/tmp/morganaxproc/MorganaXProc-IIIee_lib/*:/tmp/saxon/saxon-he-12.10.jar \
        com.xml_project.morganaxproc3.XProcEngine \
        src/xproc3/xproc-testing/run-xproc.xpl \
        -xslt-functions=src/xproc3/xproc-testing/steps-for-test-runner.xpl \
        -xslt-connector=saxon12-3 \
        -input:source=tutorial/xproc/xproc-testing-demo.xspec \
        -output:result=tutorial/xproc/xproc-testing-demo-result.html \
        -option:xspec-home=file:/tmp/xspec/
   ```

   For Windows, using Saxon 12.10:

   ```winbatch
   java -cp C:\morganaxproc\MorganaXProc-IIIee.jar;C:\morganaxproc\MorganaXProc-IIIee_lib\Saxon12-3Connector.jar;C:\morganaxproc\MorganaXProc-IIIee_lib\*;C:\saxon\saxon-he-12.10.jar ^
        com.xml_project.morganaxproc3.XProcEngine ^
        src/xproc3/xproc-testing/run-xproc.xpl ^
        -xslt-functions=src/xproc3/xproc-testing/steps-for-test-runner.xpl ^
        -xslt-connector=saxon12-3 ^
        -input:source=tutorial/xproc/xproc-testing-demo.xspec ^
        -output:result=tutorial/xproc/xproc-testing-demo-result.html ^
        -option:xspec-home=file:///C:/xspec/
   ```

   where:

   - `-cp` is the classpath for running MorganaXProc-IIIee
   - `run-xproc.xpl` is the XProc 3 harness for XProc
   - `-xslt-functions` makes certain XProc steps available from XSLT stylesheets; see **Variations** below if your XSpec test uses XProc files as test helpers
   - `-xslt-connector` is how MorganaXProc-III interfaces with Saxon; see **Variations** below if using Saxon 13
   - `-input:source` is the input port with the XSpec test to be executed
   - `-output:result` is the output port where the HTML report will be stored
   - `xspec-home` is the absolute URI of the XSpec installation

   Output:

   ```console
   =================================
   MorganaXProc-IIIee 1.8.16
   Copyright 2011-2026 by <xml-project /> Achim Berndzen
   Licensed to ...
   =================================

   Using Saxon-HE 12.10. XSLT and XQuery processor developed by Saxonica Limited.
   [08:04:27.519]
   Creating Test Runner...
   [XSLT Message] XSpec v4.1.1
   [XSLT Message] Checking for deprecated Saxon versions: Passed
   [08:04:29.182]
   Running Tests...
   [XSLT Message] Testing with SAXON HE 12.10 and MorganaXProc-IIIee 1.8.16
   [XSLT Message] Executing eg:demo with a source document, a document having @xml:id, and a wrapper element name
   [XSLT Message] returns the document, wrapped and having the specified ID.
   [XSLT Message] The original document is also available at an output port
   [XSLT Message] and an incorrect expected result appears in the HTML report.
   [XSLT Message]       FAILED
   [08:04:29.739]
   Formatting Report...
   [XSLT Message] passed: 2 / pending: 0 / failed: 1 / total: 3
   ```

   The HTML report file is created in the location specified by `-output:result`.

#### Variations

With Saxon 13.0, the `-cp` value lists the Saxon `.jar` file at the beginning instead of the end and uses `Saxon13Connector.jar` instead of `Saxon12-3Connector.jar`. Also, the `-xslt-connector` value is `saxon13` instead of `saxon12-3`.

With an XSpec test that uses one or more `x:helper` elements to point to XProc test helper files, the `-xslt-functions` value must list the helper file paths in addition to the `steps-for-test-runner.xpl` path shown above. Use a semicolon (`;`) between consecutive paths, regardless of operating system.

## Footnotes
1. Either the XSpec option `xspec-home` or the XML Calabash `catalog` option must be provided. `xspec-home` has precedence over `--catalog`.
