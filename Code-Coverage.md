## Introduction

According to [Wikipedia](https://en.wikipedia.org/wiki/Code_coverage), code coverage is a measure (usually expressed in percentage) of the amount of source code tested by a test suite. XSpec supports code coverage for XSLT and provides a report highlighting the lines of code tested by an XSpec test.

## Tutorial

The code coverage report is generated when the `-c` option is included when running XSpec command line or the `xspec.coverage.enabled` property is set to `true` when running XSpec with [Ant](Running-with-Ant).

This is an example of code coverage with the provided tutorial example included in XSpec:

```console
$ bin/xspec.sh -c tutorial/coverage/demo.xspec
Saxon script not found, invoking JVM directly instead.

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

![Code Coverage Report](images/code-coverage.png "Code Coverage Report")

Each line is color-coded:

![ignored](https://placehold.jp/14/ffffff/999999/100x20.png?text=ignored)

![hit](https://placehold.jp/14/ffffff/000000/100x20.png?text=hit)

![missed](https://placehold.jp/14/aa3333/ffffff/100x20.png?text=missed)

## Limitations

- Code coverage is currently supported only for XSLT. Code coverage for [XQuery](https://github.com/xspec/xspec/issues/36) and [Schematron](https://github.com/xspec/xspec/issues/416) calls for developement.
- Code coverage [doesn't work](https://github.com/xspec/xspec/issues/852) on Saxon 10
