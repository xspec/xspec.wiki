## Introduction

[BaseX](https://basex.org/) is an open source XML database engine and XPath/XQuery 4.0 processor. BaseX can be run as [standalone](https://docs.basex.org/main/Command-Line_Interface), [web application](https://docs.basex.org/main/Web_Application), [database server](https://docs.basex.org/main/Database_Server), or [GUI application](https://docs.basex.org/main/Graphical_User_Interface). Running XSpec tests with BaseX requires an XProc implementation.

## XProc 3
The XSpec distribution has an XProc 3 harness for running tests for XQuery. Whether the XQuery code ultimately runs with BaseX or Saxon is a configuration choice in the underlying XProc 3 processor. For instructions that use XML Calabash 3, see [XSpec test for XQuery with XProc 3 and BaseX XQuery processor](https://github.com/xspec/xspec/wiki/Running-with-XProc#xspec-test-for-xquery-with-xproc-3-and-basex-xquery-processor).

## XProc 1
The XSpec distribution has dedicated XProc 1 harnesses for BaseX, described next.

### Dependencies

[XML Calabash 1](https://www.xmlcalabash.com/archive-1.x/) is used here as an example; follow [these instructions](https://github.com/xspec/xspec/wiki/Running-with-XProc#run-an-xspec-test-with-xproc-version-1) to set up XML Calabash and store the XML Calabash jar file in a local directory (e.g. `~/xml/xmlcalabash` for Linux/macOS or `C:\xmlcalabash` for Windows).

### Run an XSpec test for XQuery with BaseX standalone

1. Download the [ZIP package of BaseX](https://basex.org/download/) and extract it to a local directory (e.g. `~/xml/basex` for Linux/macOS or `C:\basex` for Windows).

1. Make sure a required version of [Java Runtime Environment](Requirements#java) is installed, e.g.:

   ```console
   java -version
   ```

1. Make sure XSpec is available in a local path (e.g. `~/xml/xspec` for Linux/macOS or `C:\xspec` for Windows).
1. Navigate to your XSpec directory.
1. Run an XSpec test for XQuery as follows:

   For Linux/macOS:

   ```bash
   java -jar ~/xml/xmlcalabash/xmlcalabash-1.2.5-99.jar \
        -i source=tutorial/xquery-tutorial.xspec \
        -p xspec-home=file:/home/myself/xml/xspec/ \
        -p basex-jar=/home/myself/xml/basex/BaseX.jar \
        -o result=tutorial/xquery-tutorial-result.html \
        src/harnesses/basex/basex-standalone-xquery-harness.xproc
   ```

   For Windows:

   ```winbatch
   java -jar C:\xmlcalabash\xmlcalabash-1.2.5-99.jar ^
        -i source=tutorial/xquery-tutorial.xspec ^
        -p xspec-home=file:///C:/xspec/ ^
        -p basex-jar=C:\basex\BaseX.jar ^
        -o result=tutorial/xquery-tutorial-result.html ^
        src\harnesses\basex\basex-standalone-xquery-harness.xproc
   ```

   where:

   - `-jar` is the XML Calabash jar file
   - `-i source` is the input port with the XSpec test for XQuery to be executed
   - `-o result` is the output port where the HTML report will be stored
   - `-p xspec-home` is the absolute URI of the XSpec installation
   - `-p basex-jar` is the jar file of BaseX
   - `basex-standalone-xquery-harness.xproc` is the XProc harness for BaseX standalone

The output result from the command line may look like this:

```console
INFO : src/harnesses/harness-lib.xpl:267:45:passed: 1 / pending: 0 / failed: 0 / total: 1
```

And the HTML report file is created in the location specified by `-o result=`.

### Run an XSpec test for XQuery with BaseX server

To run XSpec with BaseX server using its RESTful API, run XProc just like [the steps with BaseX standalone](#run-an-xspec-test-for-xquery-with-basex-standalone) but with these differences:

- Instead of the `basex-jar` parameter, provide `endpoint`, `username`, `password` and `auth-method`
- Instead of the `basex-standalone-xquery-harness.xproc` harness, use `basex-server-xquery-harness.xproc`

For Linux/macOS:

```bash
java -jar ~/xml/xmlcalabash/xmlcalabash-1.2.5-99.jar \
     -i source=tutorial/xquery-tutorial.xspec \
     -p xspec-home=file:/home/myself/xml/xspec/ \
     -p endpoint=http://localhost:8984/rest \
     -p username=admin \
     -p password=admin \
     -p auth-method=Basic \
     -o result=tutorial/xquery-tutorial-result.html \
     src/harnesses/basex/basex-server-xquery-harness.xproc
```

For Windows:

```winbatch
java -jar C:\xmlcalabash\xmlcalabash-1.2.5-99.jar ^
     -i source=tutorial/xquery-tutorial.xspec ^
     -p xspec-home=file:///C:/xspec/ ^
     -p endpoint=http://localhost:8984/rest ^
     -p username=admin ^
     -p password=admin ^
     -p auth-method=Basic ^
     -o result=tutorial/xquery-tutorial-result.html ^
     src\harnesses\basex\basex-server-xquery-harness.xproc
```
