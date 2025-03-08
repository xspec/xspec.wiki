## Introduction

According to [Wikipedia](https://en.wikipedia.org/wiki/Code_coverage), code coverage is a measure (usually expressed in percentage) of the amount of source code tested by a test suite. XSpec supports code coverage for XSLT and provides a report highlighting the lines of code tested by an XSpec test.

## Tutorial

The code coverage report is generated when the `-c` option is included when running XSpec command line or the `xspec.coverage.enabled` property is set to `true` when running XSpec with [Ant](Running-with-Ant).

This is an example of code coverage with the provided tutorial example included in XSpec:

```console
$ bin/xspec.sh -c tutorial/coverage/demo.xspec
Creating Test Stylesheet...

Running Tests...
Collecting test coverage data; suppressing progress report...
****************************************
controller=net.sf.saxon.Controller@d29f28

Formatting Report...
passed: 1 / pending: 0 / failed: 0 / total: 1
Report available at tutorial/coverage/xspec/demo-coverage.html
Done.
```

This generates the following HTML report:

![Code Coverage Report](https://github.com/user-attachments/assets/61fa53b2-0310-4168-9fbd-44958afb36a8)

## Formatting in Report

The coverage report formats the XML nodes of the XSLT stylesheet to indicate coverage status:

![ignored](https://placehold.jp/14/ffffff/999999/100x20.png?text=ignored&css=%7B%22font-style%22%3A%22%20italic%22%7D)

![hit](https://placehold.jp/14/ffffff/000000/100x20.png?text=hit)

![missed](https://placehold.jp/14/aa3333/ffffff/100x20.png?text=missed)

![unknown](https://placehold.jp/14/ffffff/999999/100x20.png?text=unknown&css=%7B%22font-weight%22%3A%22bold%22%2C%22font-style%22%3A%22%20italic%22%7D)

## Limitations

- Code coverage is currently supported only for XSLT. Code coverage for [XQuery](https://github.com/xspec/xspec/issues/36) and [Schematron](https://github.com/xspec/xspec/issues/416) calls for development.
- In XSpec v1.6 and v2.x, code coverage requires Saxon 9.9.
- Starting in XSpec v3.0: Code coverage requires Saxon 12.4 or later.
- Starting in XSpec v3.1: Nodes are marked as _**unknown**_ in situations where XSpec has insufficient data to judge whether the node was hit or missed.
- Code Coverage does not support the use of the special `$x:saxon-config` variable. For more information, see "Code Coverage" on the [External Transformations](External-Transformations) page.


## Using v3.0 Code Coverage in Oxygen

If you use the XSpec v3.0 **XSLT Code Coverage** transformation scenario in Oxygen 26.0 or 26.1, please configure it to run with Saxon 12.4 instead of 12.3. Follow these steps:

1. [Download](https://www.saxonica.com/download/java.xml) and unzip SaxonJ 12.4 to a location of your choice.

1. In the **Transformation Scenarios** pane, duplicate **XSLT Code Coverage**.

1. In the **Options** tab of **Edit Ant Scenario** dialog, click **Libraries**.

1. In the **Libraries** dialog, click **Add**, browse to your copy of `saxon-he-12.4.jar` or other Saxon 12.4 `.jar` file, and click **OK**.

1. In the **Libraries** dialog, click the "Move Up" (up arrow) button repeatedly until the listing you added is above the `${oxygenHome}/lib/*saxon*12*.jar` listing. Then click **OK** twice to finish editing your new transformation scenario.

1. Use your duplicate transformation scenario instead of the original one.

