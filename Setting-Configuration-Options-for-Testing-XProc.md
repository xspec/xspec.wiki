Setting Saxon options and specifying an XProc processor configuration file differ depending on how tests are run. See below for details.

Details of configuration options are in the documentation for [XML Calabash 3](https://docs.xmlcalabash.com/userguide/current/running.html#cli-configuration) and [MorganaXProc-III](https://www.xml-project.com/manual/ch02.html#configuration_s1_2).

## Running with `xspec.bat` or `xspec.sh`

### Setting Saxon options when using XML Calabash 3
This is done by specifying the Saxon options in the `SAXON_CUSTOM_OPTIONS` environment variable.

### Setting Saxon options when using MorganaXProc-IIIee
The procedure depends on where the Saxon options are needed.

If Saxon configuration options are needed by the test target or XProc test helpers (e.g., due to use of `p:xslt`), do this:

1. Create a Saxon configuration file that specifies the options.
1. Create a MorganaXProc-III configuration file that includes an `xslt-config` and/or `xquery-config` element that refers to the Saxon configuration file. If you are testing steps that use `p:xslt` or `p:xquery`, it is recommended that you include the `xslt-connector` or `xquery-connector` element, respectively, in your MorganaXProc-III configuration file.
1. Specify the URI or path of the MorganaXProc-IIIee configuration file in the `MORGANAXPROC_CONFIG` environment variable.

If Saxon configuration options are needed by XSpec code that does not require the XProc processor, such as `<x:input port="source" href="myfile.xml"/>`, then specify the options in the `SAXON_CUSTOM_OPTIONS` environment variable.

### Setting XML Calabash 3 options
This is done by specifying the name of the XML Calabash 3 configuration file in the `XMLCALABASH_CONFIG` environment variable.

**NOTE:** You must not specify Saxon options in the XML Calabash 3 configuration file. If you do, error `cxerr:XI0048` will be produced. 

### Setting MorganaXProc-IIIee options
This is done by specifying the URI or path of the MorganaXProc-IIIee configuration file in the `MORGANAXPROC_CONFIG` environment variable. If you are testing steps that use `p:xslt` or `p:xquery`, it is recommended that you include the `xslt-connector` or `xquery-connector` element, respectively, in your MorganaXProc-III configuration file.

## Running with Ant

### Setting Saxon options when using XML Calabash 3
This is done by specifying the Saxon options in the `saxon.custom.options` property.

### Setting Saxon options when using MorganaXProc-IIIee
The procedure depends on where the Saxon options are needed.

If Saxon configuration options are needed by the test target or XProc test helpers (e.g., due to use of `p:xslt`), do this:

1. Create a Saxon configuration file that specifies the options.
1. Create a MorganaXProc-III configuration file that includes an `xslt-config` and/or `xquery-config` element that refers to the Saxon configuration file. If you are testing steps that use `p:xslt` or `p:xquery`, it is recommended that you include the `xslt-connector` or `xquery-connector` element, respectively, in your MorganaXProc-III configuration file.
1. Specify the URI or path of the MorganaXProc-IIIee configuration file in the `xspec.morganaxproc.config` property.

If Saxon configuration options are needed by XSpec code that does not require the XProc processor, such as `<x:input port="source" href="myfile.xml"/>`, then specify the options in the `saxon.custom.options` property.

### Setting XML Calabash 3 options
This is done by specifying the absolute URI of the XML Calabash 3 configuration file in the `xspec.xmlcalabash.config` property. The value must be an absolute URI, using forward slashes '/' e.g. `file:///C:/xmlcalabash/xmlcalabash3.xml`.

**NOTE:** You must not specify Saxon options in the XML Calabash 3 configuration file. If you do, error `cxerr:XI0048` will be produced. 

### Setting MorganaXProc-IIIee options
This is done by specifying the URI or path of the MorganaXProc-IIIee configuration file in the `xspec.morganaxproc.config` property. If you are testing steps that use `p:xslt` or `p:xquery`, it is recommended that you include the `xslt-connector` or `xquery-connector` element, respectively, in your MorganaXProc-III configuration file.

## Running with XProc Pipeline

### Setting Saxon and XML Calabash 3 options
This is done by specifying the options in the XML Calabash 3 configuration file, and specifying the location of the configuration file in the normal XML Calabash way.

### Setting Saxon and MorganaXProc-IIIee options
Create a Saxon configuration file that specifies the Saxon configuration options, if any. Create a MorganaXProc-III configuration file that specifies the MorganaXProc-III configuration options. This file can include an `xslt-config` and/or `xquery-config` element that refers to the Saxon configuration file. When you invoke MorganaXProc-III, use the `-config` option to refer to the MorganaXProc-III configuration file.
