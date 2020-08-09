In order to run the tests the XSpec test suite is transformed into an XSLT stylesheet which imports the stylesheet being tested. Running this stylesheet results in an XML document that holds the results which is then transformed into an HTML report. The two stylesheets involved in this process are:

- [generate-xspec-tests.xsl](https://github.com/xspec/xspec/blob/master/src/compiler/generate-xspec-tests.xsl) to transform the XSpec document into XSLT
- [format-xspec-report.xsl](https://github.com/xspec/xspec/blob/master/src/reporter/format-xspec-report.xsl) to transform the XML report into HTML

Two scripts are provided that will perform this pipeline for you:

- [xspec.bat](https://github.com/xspec/xspec/blob/master/bin/xspec.bat) a Windows batch script
- [xspec.sh](https://github.com/xspec/xspec/blob/master/bin/xspec.sh) a bash script for Mac and Linux

Note that you will have to set up the environment variables to match the location of Saxon on your system. Make sure that you follow the installation instructions for [Mac/Linux](Installation-on-Mac-and-Linux) or [Windows](Installation-on-Windows) before running the script. To run the batch/shell scripts, run the following command from the `xspec` root directory.

For Mac/Linux:

```shell
bin/xspec.sh my-tests.xspec
```

For Windows:

```winbatch
bin\xspec.bat my-tests.xspec
```

If you prefer, you can run XSpec with [Ant](Running-with-Ant) and [Maven](Running-with-Maven).

You can also use XProc for which you need to use the harness corresponding to your target processor and language. The target processor is the processor to run the tests (e.g. BaseX, eXist, MarkLogic, or Saxon) and the target language is XSLT or XQuery. For instance, [saxon-xslt-harness.xproc](https://github.com/xspec/xspec/blob/master/src/harnesses/saxon/saxon-xslt-harness.xproc) runs XSLT test suites using Saxon and [ml-xquery-harness.xproc](https://github.com/xspec/xspec/blob/master/src/harnesses/marklogic/ml-xquery-harness.xproc) sends them to MarkLogic in order to be evaluated. For example, to run XSpec via XProc using Saxon:

```
java com.xmlcalabash.drivers.Main -i source=my-tests.xspec saxon-xslt-harness.xproc
```

XSpec is also integrated out-of-the-box in [Oxygen](Running-with-Oxygen).
