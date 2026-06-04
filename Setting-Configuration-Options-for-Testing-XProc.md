Setting Saxon options and specifying a XML Calabash3 configuration file differ depending on how tests are run. See below for details.

Details of the XML Calabash 3 configuration options are in the [User Guide](https://docs.xmlcalabash.com/userguide/current/running.html#cli-configuration).

## Running with `xspec.bat` or `xspec.sh`

### Setting Saxon options
This is done the same way as for other testing scenarios by specifying the options in the `SAXON_CUSTOM_OPTIONS` environment variable.
 
### Setting XML Calabash 3 options
This is done by specifying the name of the XML Calabash 3 configuration file in the `XMLCALABASH_CONFIG` environment variable.

**NOTE:** You must not specify Saxon options in the XML Calabash 3 configuration file. If you do, error `cxerr:XI0048` will be produced. 

## Running with Ant

### Setting Saxon options
This is done the same way as for other testing scenarios by specifying the options in the `saxon.custom.options` property.

### Setting XML Calabash 3 options
This is done by specifying the absolute URI of the XML Calabash 3 configuration file in the `xspec.xmlcalabash.config` property. The value must be an absolute URI, using forward slashes '/' e.g. `file:///C:/xmlcalabash/xmlcalabash3.xml`.

**NOTE:** You must not specify Saxon options in the XML Calabash 3 configuration file. If you do, error `cxerr:XI0048` will be produced. 

## Running with XML Calabash 3

### Setting Saxon and XML Calabash 3 options
This is done by specifying the options in the XML Calabash 3 configuration file, and specifying the location of the configuration file in the normal XML Calabash way.

