## Introduction

[BaseX](http://basex.org/) is an open source XML database engine and XPath/XQuery 3.1 processor. BaseX can be run as [standalone](http://docs.basex.org/wiki/Standalone_Mode), [web application](http://docs.basex.org/wiki/Web_Application), [database server](http://docs.basex.org/wiki/Database_Server), [GUI application](http://docs.basex.org/wiki/Graphical_User_Interface), etc.

## Dependencies

In order to run XSpec tests with BaseX an XProc implementation needs to be installed first. [XML Calabash](http://xmlcalabash.com/) is used here as an example, follow [these instructions](Running-with-XProc) to set up XML Calabash and store the XML Calabash jar file in a local directory (e.g. `~/xml/xmlcalabash` for Linux/MacOS or `C:\xmlcalabash` for Windows).

## Run an XSpec test for XQuery with BaseX standalone

1. Download the [.jar file of BaseX](http://files.basex.org/maven/org/basex/basex/8.6.4/basex-8.6.4.jar) (BaseX 8.6.4 is used here) and store it in a local directory (e.g. ```~/xml/basex``` for Linux/MacOS or ```C:\basex``` for Windows).  
2. Make sure Java 1.7 or better is installed, e.g.:

    ```
    java -version
    ``` 
3. Make sure XSpec is available in a local path (e.g. ```~/xml/xspec``` for Linux/MacOS or ```C:\xspec``` for Windows).
4. Navigate to your XSpec directory.
5. Run an XSpec test for XQuery as follows:

    For Linux/MacOS:
    ```bash
	java -cp ~/xml/xmlcalabash/xmlcalabash-1.1.16-97.jar com.xmlcalabash.drivers.Main \
     	-i source=tutorial/xquery-tutorial.xspec \
     	-p xspec-home=file:///home/myself/xml/xspec/ \
     	-p basex-jar=/home/myself/xml/basex/basex-8.6.4.jar \
     	-o result=tutorial/xquery-tutorial-result.html \
     	src/harnesses/basex/basex-standalone-xquery-harness.xproc
    ```

    For Windows:
    ```winbatch
    java -cp C:\xmlcalabash\xmlcalabash-1.1.16-97.jar com.xmlcalabash.drivers.Main ^
         -i source=tutorial/xquery-tutorial.xspec ^
         -p xspec-home=file:///C:/xspec/ ^
         -p basex-jar=C:\basex\basex-8.6.4.jar ^
         -o result=tutorial/xquery-tutorial-result.html ^
         src\harnesses\basex\basex-standalone-xquery-harness.xproc
    ```

    where:

    ```-cp``` is the classpath where XML Calabash is installed

    ```-i source``` is the input port with the XSpec test for XQuery to be executed

    ```-o result``` is the output port where the HTML report will be stored

    ```-p xspec-home``` is the absolute URI of the XSpec installation

    ```-p basex-jar``` is the jar file of BaseX 

    ```basex-standalone-xquery-harness.xproc``` is the XProc harness for BaseX standalone 

   The output result from the command line may look like this:

    ```
	INFO : src/harnesses/harness-lib.xpl:267:45:passed: 1 / pending: 0 / failed: 0 / total: 1
    ```
   And the HTML report file is created in the location specified by `-o result=`.

## Run an XSpec test for XQuery with BaseX server

To run XSpec with BaseX server using its RESTful API, run XProc just like [the steps with BaseX standalone](#run-an-xspec-test-for-xquery-with-basex-standalone) but with these differences:

* Instead of `basex-jar` parameter, provide `endpoint`, `username`, `password` and `auth-method`
* Instead of `basex-standalone-xquery-harness.xproc` harness, use `basex-server-xquery-harness.xproc`

For Linux/MacOS:

```bash
java -cp ~/xml/xmlcalabash/xmlcalabash-1.1.16-97.jar com.xmlcalabash.drivers.Main \
     -i source=tutorial/xquery-tutorial.xspec \
     -p xspec-home=file:///home/myself/xml/xspec/ \
     -p endpoint=http://localhost:8984/rest \
     -p username=admin \
     -p password=admin \
     -p auth-method=Basic \
     -o result=tutorial/xquery-tutorial-result.html \
     src/harnesses/basex/basex-server-xquery-harness.xproc
```

For Windows:

```winbatch
java -cp C:\xmlcalabash\xmlcalabash-1.1.16-97.jar com.xmlcalabash.drivers.Main ^
     -i source=tutorial/xquery-tutorial.xspec ^
     -p xspec-home=file:///C:/xspec/ ^
     -p endpoint=http://localhost:8984/rest ^
     -p username=admin ^
     -p password=admin ^
     -p auth-method=Basic ^
     -o result=tutorial/xquery-tutorial-result.html ^
     src\harnesses\basex\basex-server-xquery-harness.xproc
```
