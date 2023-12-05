## Schematron does not visit text nodes by default

Suppose you have this Schematron schema containing `<sch:rule context="text()">`:

**test.sch**

```xml
<sch:schema queryBinding="xslt2" xmlns:sch="http://purl.oclc.org/dsdl/schematron">
    <sch:pattern>
        <sch:rule context="text()">
            <sch:report id="above-mentioned" role="info" test="matches(., 'above-mentioned')"
                >Forbidden word: above-mentioned</sch:report>
        </sch:rule>
    </sch:pattern>
</sch:schema>
```

And suppose you test it with this XSpec:

**test1.xspec**

```xml
<x:description schematron="test.sch" xmlns:x="http://www.jenitennison.com/xslt/xspec">
    <x:scenario focus="test this framework" label="above-mentioned">
        <x:context>
            <conbody>
                <p>above-mentioned</p>
            </conbody>
        </x:context>
        <x:expect-report id="above-mentioned" role="info" />
        <x:expect-report id="above-mentioned" location="//text()[. eq 'above-mentioned']" role="info" />
    </x:scenario>
</x:description>
```

Both of `expect-report` tests fail:

```console
C:\test>xspec.bat -s test1.xspec
...
report above-mentioned info
      FAILED
report above-mentioned info //text()[. eq 'above-mentioned']
      FAILED
...
passed: 0 / pending: 0 / failed: 2 / total: 2
```

They fail, because [the _skeleton_ Schematron implementation](https://github.com/Schematron/schematron) bundled into XSpec does not visit text nodes by default:

- [_Default value for the "only-child-elements" parameter_](https://github.com/Schematron/schematron/issues/45)
- [_Default value for the "visit-text" parameter_](https://github.com/Schematron/schematron/issues/46)

## Setting global parameters for Schematron to visit text nodes

To make `<sch:rule context="text()">` work, you need to tell the _skeleton_ Schematron implementation to visit text nodes:

**test2.xspec**

```xml
<x:description schematron="test.sch" xmlns:x="http://www.jenitennison.com/xslt/xspec">
    <x:param name="only-child-elements">false</x:param>
    <x:param name="visit-text">true</x:param>

    <x:scenario focus="test this framework" label="above-mentioned">
        <x:context>
            <conbody>
                <p>above-mentioned</p>
            </conbody>
        </x:context>
        <x:expect-report id="above-mentioned" role="info" />
        <x:expect-report id="above-mentioned" location="//text()[. eq 'above-mentioned']" role="info" />
    </x:scenario>
</x:description>
```

Note that this revised XSpec has two global parameters (`/x:description/x:param`). They are passed to the Schematron implementation.

This time the _skeleton_ Schematron implementation visits text nodes and the 1st `expect-report` is now successful:

```console
C:\test>xspec.bat -s test2.xspec
...
report above-mentioned info
report above-mentioned info //text()[. eq 'above-mentioned']
...
ERROR in svrl:successful-report/@location: Expression above-mentioned should point to one node.

*** Error running the test suite
```

The 2nd `expect-report` generates a fatal error, because it has `@location` and the _skeleton_ Schematron implementation cannot handle `@location` with text nodes. In this case, the _skeleton_ Schematron implementation generates SVRL containing a broken `svrl:successful-report/@location`.

## Using another implementation of Schematron

To make `@location` work with text nodes, you have to fix the _skeleton_ Schematron implementation privately or use another implementation of Schematron.

For example, you can use another Schematron implementation called [SchXslt](https://github.com/schxslt/schxslt):

```console
C:\test>set "SCHEMATRON_XSLT_INCLUDE=https://github.com/schxslt/schxslt/raw/v1.9.5/core/src/main/resources/xslt/2.0/include.xsl"

C:\test>set "SCHEMATRON_XSLT_EXPAND=https://github.com/schxslt/schxslt/raw/v1.9.5/core/src/main/resources/xslt/2.0/expand.xsl"

C:\test>set "SCHEMATRON_XSLT_COMPILE=https://github.com/schxslt/schxslt/raw/v1.9.5/core/src/main/resources/xslt/2.0/compile-for-svrl.xsl"

C:\test>xspec.bat -s test1.xspec
...
report above-mentioned info
report above-mentioned info //text()[. eq 'above-mentioned']
...
passed: 2 / pending: 0 / failed: 0 / total: 2
```

This time the 2nd `expect-report` is successful.

Also note that SchXslt visits text nodes by default. You don't need to set global `x:param` in XSpec. That's why in the above example, `test1.xspec` (not `test2.xspec`) is used.

On Ant, specify the Schematron implementation via Ant properties. The following example assumes you downloaded the `schxslt-1.9.5-xslt-only.zip` package from the [SchXslt release page](https://github.com/schxslt/schxslt/releases) and extracted it into an empty directory `C:\schxslt-1.9.5-xslt-only\`:

```console
C:\test>ant -buildfile "...\build.xml" -lib "...\saxon9he.jar" -Dtest.type=s -Dxspec.xml="...\test1.xspec" -Dxspec.schematron.preprocessor.step1="C:\schxslt-1.9.5-xslt-only\schxslt-1.9.5\2.0\include.xsl" -Dxspec.schematron.preprocessor.step2="C:\schxslt-1.9.5-xslt-only\schxslt-1.9.5\2.0\expand.xsl" -Dxspec.schematron.preprocessor.step3="C:\schxslt-1.9.5-xslt-only\schxslt-1.9.5\2.0\compile-for-svrl.xsl"
...
     [java] report above-mentioned info
     [java] report above-mentioned info //text()[. eq 'above-mentioned']
...
     [xslt] passed: 2 / pending: 0 / failed: 0 / total: 2
```
