XSpec is automatically tested via GitHub Actions, Azure Pipelines and AppVeyor every time a pull request is submitted or merged into the main branch. Contributors can also run the test suite locally before submitting a pull request; doing so usually avoids breaking tests and speeds up the review process.

## Contents

- [Installing Prerequisites](#installing-prerequisites)
- [(Optional) Setting XSpec Test Environment](#optional-setting-xspec-test-environment)
- [Installing Dependencies](#installing-dependencies)
- [Running Test Suites](#running-test-suites)
- [Tips](#tips)

## Installing Prerequisites

### Java

As always, Java Runtime Environment must be installed.

<details>
<summary>Details</summary>

#### Linux

```shell
sudo apt install default-jre
```

#### Windows

Download the installer from [Java SE Runtime Environment 8](https://www.oracle.com/java/technologies/downloads/#jre8-windows) or [OpenJDK 17](https://learn.microsoft.com/en-us/java/openjdk/download#openjdk-17). Run it to complete the installation.

</details>

### Bats

For Linux/macOS, you need [Bats](https://github.com/bats-core/bats-core) v1.8.0+:

<details>
<summary>Details</summary>

#### Linux

```shell
sudo npm install -g bats
```

#### macOS

```shell
brew install bats-core
```

#### Windows

Bats is not necessary.

</details>

### curl

`curl` command line tool is used for downloading the test dependencies.

<details>
<summary>Details</summary>

#### Linux

```shell
sudo apt install curl
```

#### Windows

Windows 10 1803 or later has `curl` built-in.

For older versions of Windows, installing [`curl`](https://curl.se/) and including it in `PATH` may work. (not tested)

</details>

### tar

`tar` command line tool is used for extracting the test dependencies.

<details>
<summary>Details</summary>

#### Windows

Windows 10 1803 or later has `tar` built-in.

For older versions of Windows, install [`7z`](https://www.7-zip.org/) command line tool instead and include it in `PATH`.

</details>

## (Optional) Setting XSpec Test Environment

XSpec is tested against multiple sets of dependencies. If the default set is sufficient for your local testing, you can skip this step.

If you need to test locally against a particular set of dependencies (e.g., you are upgrading the Saxon version used in testing and, therefore, need to run that particular version), this step configures that set. Do this step whenever you open a new terminal (or command prompt).

1. Look in the `test/ci/env/` directory for the `.env` files other than `global.env`. These text files define the different test environments. In that directory, the `README.md` file has some notes about the syntax the `.env` files use.
2. Find the `.env` file that corresponds to the set of dependencies you want to use for your local testing.
3. Set the `XSPEC_TEST_ENV` environment variable to the filename stem of the `.env` file you want to use. For instance, enter `export XSPEC_TEST_ENV=saxon-10` on Linux/macOS or `set XSPEC_TEST_ENV=saxon-10` on Windows.

## Installing Dependencies

After installing the [prerequisites](#installing-prerequisites), you need to install the dependencies. Installation is automated via scripts named `install-deps.sh` and `install-deps.cmd`, but here are some references.

- [Apache Ant](https://ant.apache.org/)
- [Saxon-HE (Java)](https://www.saxonica.com/download/java.xml)
- [XML Resolver](https://www.xmlresolver.org/)
- [Apache XML Resolver (part of Apache XML Commons)](https://xerces.apache.org/xml-commons/)
- [XML Calabash](https://xmlcalabash.com/)
- [BaseX](https://basex.org/)

The scripts install dependencies in a temporary directory and some volatile environment variables are set for the current terminal (or command prompt). Since they are volatile, you need to do this installation whenever you open a new terminal (or command prompt).

### Linux/macOS

Run `test/ci/install-deps.sh` with `source`:

<details>
<summary>Details</summary>

```console
$ source test/ci/install-deps.sh
Setting up saxon-12
...
```

</details>

Check the installation state with `test/ci/print-env.sh`:

<details>
<summary>Details</summary>

(Some lines omitted for brevity.)

```console
$ test/ci/print-env.sh

=== Print JRE version
openjdk version "17.0.17" 2025-10-21

=== Print JDK version
javac 17.0.17

=== Print Ant version
Apache Ant(TM) version 1.10.14 compiled on August 16 2023

=== Print Saxon version
SAXON-J-HE 12.9 from Saxonica (build 98414833)

=== Check XML Calabash for XProc 3
XML Calabash version 3.0.47 (build ac753eaa.1a5.111109, 17 May 2026)

=== Print Apache XML Resolver version
XmlResolver 1.2

=== Print XMLResolver.org XML Resolver files
/tmp/xspec-test-deps/xmlresolver-5.3.3/lib/xmlresolver-5.3.3-data.jar
/tmp/xspec-test-deps/xmlresolver-5.3.3/lib/xmlresolver-5.3.3.jar

=== Check BaseX
BaseX 12.4 [Standalone]

=== Check BaseX server start and stop
HTTP Server was started (port: 8080).
HTTP Server was stopped (port: 8080).

=== Print environment variables
APACHE_XMLRESOLVER_JAR=/tmp/xspec-test-deps/apache-xmlresolver-1.2/resolver.jar
BASEX_JAR=/tmp/xspec-test-deps/basex-12.4/basex/BaseX.jar
SAXON_JAR=/tmp/xspec-test-deps/saxon-12.9/saxon-he-12.9.jar
XMLCALABASH3_JAR=/tmp/xspec-test-deps/xmlcalabash-3.0.47/xmlcalabash-app-3.0.47.jar
XMLRESOLVERORG_XMLRESOLVER_CP=/tmp/xspec-test-deps/xmlresolver-5.3.3/lib/*
```

</details>

### Windows

Run `test\ci\install-deps.cmd`:

<details>
<summary>Details</summary>

```console
C:\xspec>test\ci\install-deps.cmd
Setting up saxon-12
...
```

</details>

Check the installation state with `test\ci\print-env.cmd`:

<details>
<summary>Details</summary>

(Some lines omitted for brevity.)

```console
C:\xspec>test\ci\print-env.cmd

=== Print JRE version
openjdk version "17.0.17" 2025-10-21

=== Print JDK version
javac 17.0.17

=== Print Ant version
Apache Ant(TM) version 1.10.14 compiled on August 16 2023

=== Print Saxon version
SAXON-J-HE 12.9 from Saxonica (build 98414833)

=== Check XML Calabash for XProc 3
XML Calabash version 3.0.47 (build ac753eaa.1a5.111109, 17 May 2026)

=== Print Apache XML Resolver version
XmlResolver 1.2

=== Print XMLResolver.org XML Resolver files
C:\...\Temp\xspec-test-deps\xmlresolver-5.3.3\lib\xmlresolver-5.3.3-data.jar
C:\...\Temp\xspec-test-deps\xmlresolver-5.3.3\lib\xmlresolver-5.3.3.jar

=== Check BaseX
BaseX 12.4 [Standalone]

=== Check BaseX server start and stop
HTTP Server was started (port: 8080).
HTTP Server was stopped (port: 8080).

=== Print environment variables
APACHE_XMLRESOLVER_JAR=C:\...\Temp\xspec-test-deps\apache-xmlresolver-1.2\resolver.jar
BASEX_JAR=C:\...\Temp\xspec-test-deps\basex-12.4\basex\BaseX.jar
SAXON_JAR=C:\...\Temp\xspec-test-deps\saxon-12.9\saxon-he-12.9.jar
XMLCALABASH3_JAR=C:\...\Temp\xspec-test-deps\xmlcalabash-3.0.47\xmlcalabash-app-3.0.47.jar
XMLRESOLVERORG_XMLRESOLVER_CP=C:\...\Temp\xspec-test-deps\xmlresolver-5.3.3\lib\*
```

</details>

## Running Test Suites

After installing the [prerequisites](#installing-prerequisites) and the [dependencies](#installing-dependencies), you should now be able to run the XSpec test suites on your machine. Go to the xspec directory on the branch you want to test and run the following scripts for executing the full test suite:

- [Bats tests](#bats-tests)
- [XSpec tests](#xspec-tests)
- [End-to-end tests](#end-to-end-tests)

### Bats tests

This test suite ensures that XSpec behaves as expected under specific conditions.
If you are missing a dependency, the test suite should be able to tell you what is missing or skip some tests.

<details>
<summary>Details</summary>

#### Linux/macOS

```console
$ test/run-bats.sh
...
75 tests, 0 failures
```

#### Windows

It should end with `EXIT_CODE=0`.

```console
C:\xspec>test\run-bats.cmd
=== START TEST CASES ================================================
...
=== END TEST CASES ==================================================
EXIT_CODE=0
```

</details>

### Bats tests requiring MorganaXProc-IIIee

This test suite isolates test cases that require a license for MorganaXProc-III Extended Edition. The test suite does not run in GitHub or other CI platforms because the license is not available there. Users who have an installation and license for MorganaXProc-IIIee can run this test suite locally.

<details>
<summary>Details</summary>

#### Linux/macOS, Saxon 12

```bash
export XSPEC_TEST_ENV=saxon-12
cd test
source ci/install-deps.sh
export MORGANAXPROC_HOME=/morganaxproc
export MORGANAXPROC_CP=$MORGANAXPROC_HOME/MorganaXProc-IIIee.jar:$MORGANAXPROC_HOME/MorganaXProc-IIIee_lib/Saxon12-3Connector.jar:$MORGANAXPROC_HOME/MorganaXProc-IIIee_lib/*:$SAXON_JAR
export MORGANAXPROC_XSLT_CONNECTOR=saxon12-3
export MORGANAXPROC_INIT=saxon12-3
bash run-bats-morganaxproc.sh
```

#### Linux/macOS, Saxon 13

```bash
export XSPEC_TEST_ENV=saxon-13
cd test
source ci/install-deps.sh
export MORGANAXPROC_HOME=/morganaxproc
export MORGANAXPROC_CP=$SAXON_JAR:$MORGANAXPROC_HOME/MorganaXProc-IIIee.jar:$MORGANAXPROC_HOME/MorganaXProc-IIIee_lib/Saxon13Connector.jar:$MORGANAXPROC_HOME/MorganaXProc-IIIee_lib/*
export MORGANAXPROC_XSLT_CONNECTOR=saxon13
export MORGANAXPROC_INIT=saxon13
bash run-bats-morganaxproc.sh
```

#### Windows, Saxon 12

It should end with `EXIT_CODE=0`.

```winbatch
set XSPEC_TEST_ENV=saxon-12
cd test
ci\install-deps.cmd
set MORGANAXPROC_HOME=C:\morganaxproc
set MORGANAXPROC_CP=%MORGANAXPROC_HOME%\MorganaXProc-IIIee.jar;%MORGANAXPROC_HOME%\MorganaXProc-IIIee_lib\Saxon12-3Connector.jar;%MORGANAXPROC_HOME%\MorganaXProc-IIIee_lib\*;%SAXON_JAR%
set MORGANAXPROC_XSLT_CONNECTOR=saxon12-3
set MORGANAXPROC_INIT=saxon12-3
set XPROC_PROCESSOR=morganaxproc
run-bats-morganaxproc.cmd
```

#### Windows, Saxon 13

It should end with `EXIT_CODE=0`.

```winbatch
set XSPEC_TEST_ENV=saxon-13
cd test
ci\install-deps.cmd
set MORGANAXPROC_HOME=C:\morganaxproc
set MORGANAXPROC_CP=%SAXON_JAR%;%MORGANAXPROC_HOME%\MorganaXProc-IIIee.jar;%MORGANAXPROC_HOME%\MorganaXProc-IIIee_lib\Saxon13Connector.jar;%MORGANAXPROC_HOME%\MorganaXProc-IIIee_lib\*
set MORGANAXPROC_XSLT_CONNECTOR=saxon13
set MORGANAXPROC_INIT=saxon13
set XPROC_PROCESSOR=morganaxproc
run-bats-morganaxproc.cmd
```

</details>

### XSpec tests

This test suite ensures that `test/*.xspec` files produce no Failure result on Schematron/XQuery/XSLT/XProc, which ensures there is no regression in the core logic of XSpec (`src/compiler` in particular). See [README](https://github.com/xspec/xspec/tree/main/test/ant) for details.

It should end with `BUILD SUCCESSFUL`.

<details>
<summary>Details</summary>

#### Linux/macOS

```console
$ test/run-xspec-tests-ant.sh
Buildfile: .../xspec/test/ant/build.xml
...
BUILD SUCCESSFUL
Total time: 3 minutes 55 seconds
```

#### Windows

```console
C:\xspec>test\run-xspec-tests-ant.cmd
...
Buildfile: C:\xspec\test\ant\build.xml
...
BUILD SUCCESSFUL
Total time: 1 minute 3 seconds
```

</details>

### End-to-end tests

These test suites ensure that `test\end-to-end\cases\*.xspec` and `test\end-to-end\cases-coverage\*.xspec` files produce the report files as expected on Schematron/XQuery/XSLT/XProc. See [README](https://github.com/xspec/xspec/tree/main/test/end-to-end) for details.

Each one should end with `BUILD SUCCESSFUL`.

<details>
<summary>Details</summary>

#### Linux/macOS

```console
$ test/end-to-end/run-e2e-tests.sh
Buildfile: .../xspec/test/end-to-end/ant/run-e2e-tests/build.xml
...
BUILD SUCCESSFUL
Total time: 2 minutes 31 seconds

$ test/end-to-end/run-e2e-coverage-tests.sh
Buildfile: .../xspec/test/end-to-end/ant/run-e2e-tests/build.xml
...
BUILD SUCCESSFUL
Total time: 23 seconds

```

#### Windows

```console
C:\xspec>test\end-to-end\run-e2e-tests.cmd
...
Buildfile: C:\xspec\test\end-to-end\ant\run-e2e-tests\build.xml
...
BUILD SUCCESSFUL
Total time: 52 seconds

C:\xspec>test\end-to-end\run-e2e-coverage-tests.cmd
...
Buildfile: C:\xspec\test\end-to-end\ant\run-e2e-tests\build.xml
...
BUILD SUCCESSFUL
Total time: 23 seconds
```

</details>

## Tips

- If you don't have computers running all the platforms on which XSpec is tested, a hypervisor such as [VirtualBox](https://www.virtualbox.org/) might be helpful. For instance, your Linux computer can run VirtualBox with a virtual machine for Windows. Conversely, your Windows computer can run VirtualBox with a virtual machine for Linux.
- Windows virtual machines for various hypervisors, including VirtualBox, are available for testing. They are valid for 90 days and can be downloaded at the [Microsoft website](https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/). [Note: Preceding link does not work as of 2026-08-13; [possible replacement](https://www.microsoft.com/en-us/software-download/windows11).]
- Do not try to run all the test suite commands in parallel in multiple shell windows, as the commands can interfere with each other.
- Do not press Ctrl+c before the tests finish running. That could cause intermediate files to remain in your workspace, which could cause your next test run to fail.
- If you have in-progress test files with file names ending with `.xspec`, they might get run as part of the test suite. If you expect them to fail and don't want those failures to interfere with the test suite results, you can mark failing scenarios as pending or rename the files to avoid ending with `.xspec`.
- If you want to run some of the Bats test cases and skip all the other cases, you can set `--filter` parameter of `run-bats.sh` or `run-bats.cmd`. The value is a pattern you want to match against the test cases' names (that is, `//case/@name` in `collection.xml`, or what follows `@test` in `xspec.bats`). Example:

  **Linux/macOS**

  ```console
  $ test/run-bats.sh --filter "CUSTOM|HOME"
   ✓ XSPEC_HOME
   ✓ XSPEC_HOME is not a directory
   ✓ XSPEC_HOME seems to be corrupted
   ✓ SAXON_CP has precedence over SAXON_HOME
   ✓ invoking xspec using SAXON_HOME finds Saxon jar
   ✓ invoking xspec for XSLT with SAXON_CUSTOM_OPTIONS
   ✓ invoking xspec for XQuery with SAXON_CUSTOM_OPTIONS

  7 tests, 0 failures
  ```

  **Windows**

  ```console
  C:\xspec>test\run-bats.cmd --filter "CUSTOM|HOME"
  7 test case(s) (Filter: "CUSTOM|HOME")
  === START TEST CASES ================================================
  CASE #1: XSPEC_HOME
  ...
  ...PASS
  CASE #2: XSPEC_HOME is not a directory
  ...
  ...PASS
  CASE #3: XSPEC_HOME seems to be corrupted
  ...
  ...PASS
  CASE #4: SAXON_CP has precedence over SAXON_HOME
  ...
  ...PASS
  CASE #5: invoking xspec using SAXON_HOME finds Saxon jar
  ...
  ...PASS
  CASE #6: invoking xspec for XSLT with SAXON_CUSTOM_OPTIONS
  ...
  ...PASS
  CASE #7: invoking xspec for XQuery with SAXON_CUSTOM_OPTIONS
  ...
  ...PASS
  === END TEST CASES ==================================================
  EXIT_CODE=0
  ```

- If you want to inspect temporary files after running Bats, you can set `--no-tempdir-cleanup` command line option and check the temporary directory:

  ```console
  $ test/run-bats.sh --no-tempdir-cleanup
  ...
  BATS_TEST_TMPDIR: /tmp/bats-run-qqggFd
  ```

  This option is not available on Windows.

- [XSpec tests](#xspec-tests) and [End-to-end tests](#end-to-end-tests) run in parallel, and interspersed log messages can make it difficult to tell which test caused an Ant failure. When investigating a failure in your local workspace, consider temporarily specifying `thread.count=1` Ant property:

  **Linux/macOS**

  ```bash
  test/run-xspec-tests-ant.sh -Dthread.count=1
  ```

  ```bash
  test/end-to-end/run-e2e-tests.sh -Dthread.count=1
  ```

  ```bash
  test/end-to-end/run-e2e-coverage-tests.sh -Dthread.count=1
  ```

  **Windows**

  ```winbatch
  test\run-xspec-tests-ant.cmd -Dthread.count=1
  ```

  ```winbatch
  test\end-to-end\run-e2e-tests.cmd -Dthread.count=1
  ```

  ```winbatch
  test\end-to-end\run-e2e-coverage-tests.cmd -Dthread.count=1
  ```

  That way, XSpec tests will run sequentially.

- If you have a log from [XSpec tests](#xspec-tests) with interspersed messages and have trouble finding out which specific XSpec test failed, look for the message about `test/ant/worker/build-worker.xml` in the stack of error messages. If it references a line number in this generated file, that line should provide the path to the failing test.

- If you want to run only some of the test cases of [XSpec tests](#xspec-tests) or [End-to-end tests](#end-to-end-tests), you can set `xspecfiles.dir.url.query` Ant property:

  **Linux/macOS**

  ```bash
  test/run-xspec-tests-ant.sh -Dxspecfiles.dir.url.query="select=issue-*.xspec"
  ```

  ```bash
  test/end-to-end/run-e2e-tests.sh -Dxspecfiles.dir.url.query="select=issue-*.xspec"
  ```

  ```bash
  test/end-to-end/run-e2e-coverage-tests.sh -Dxspecfiles.dir.url.query="select=issue-*.xspec"
  ```

  **Windows**

  ```winbatch
  test\run-xspec-tests-ant.cmd -Dxspecfiles.dir.url.query="select=issue-*.xspec"
  ```

  ```winbatch
  test\end-to-end\run-e2e-tests.cmd -Dxspecfiles.dir.url.query="select=issue-*.xspec"
  ```

  ```winbatch
  test\end-to-end\run-e2e-coverage-tests.cmd -Dxspecfiles.dir.url.query="select=issue-*.xspec"
  ```

  `xspecfiles.dir.url.query` Ant property is used when scanning the test case directory. It works as a query parameter of URI passed to [Saxon's `fn:collection()` implementation](https://www.saxonica.com/documentation10/index.html#!sourcedocs/collections).
