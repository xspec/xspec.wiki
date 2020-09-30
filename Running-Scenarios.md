In order to run the tests, the XSpec test suite is compiled into a stylesheet or a query which imports the stylesheet or query being tested. Running this compiled stylesheet or query results in an XML document that holds the test results. This XML report is then formatted into an HTML report.

Several facilities are provided for you to perform this pipeline:

## Shell/Batch Scripts

- [xspec.sh](https://github.com/xspec/xspec/blob/master/bin/xspec.sh)

  a bash script for Mac and Linux

- [xspec.bat](https://github.com/xspec/xspec/blob/master/bin/xspec.bat)

  a Windows batch script

Note that you will have to set up the environment variables to match the location of Saxon on your system. Make sure that you follow the installation instructions for [Mac/Linux](Installation-on-Mac-and-Linux) or [Windows](Installation-on-Windows) before running the script. To run the shell/batch scripts, run the following command from the XSpec root directory.

For Mac/Linux:

```shell
bin/xspec.sh my-tests.xspec
```

For Windows:

```winbatch
bin\xspec.bat my-tests.xspec
```

## Ant

If you prefer, you can run XSpec with [Ant](Running-with-Ant) which is far faster and more feature-rich than the shell/batch scripts.

## Other Tools

Other tools you can integrate XSpec with are [Maven](Running-with-Maven), [XProc](Running-with-XProc) and [Oxygen](Running-with-Oxygen).
