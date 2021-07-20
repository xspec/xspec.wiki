## Schematron fails to visit attributes

Suppose you have this Schematron schema containing `<sch:rule context="@media-type">`:

**test.sch**

```xml
<sch:schema queryBinding="xslt2" xmlns:sch="http://purl.oclc.org/dsdl/schematron">
    <sch:pattern>
        <sch:rule context="@media-type">
            <sch:assert test=". = 'text/plain'">A media-type attribute must be an allowed value.</sch:assert>
        </sch:rule>
    </sch:pattern>
</sch:schema>
```

And suppose you test it with this XSpec:

**test.xspec**

```xml
<x:description schematron="test.sch" xmlns:x="http://www.jenitennison.com/xslt/xspec">
    <x:scenario label="when a media-type attribute is not an allowed value">
        <x:context>
            <rlink media-type="image/png" />
        </x:context>
        <x:expect-assert label="that should raise an assertion failure" />
    </x:scenario>
</x:description>
```

The test fails:

```console
C:\test>xspec.bat -s test.xspec
...
when a media-type attribute is not an allowed value
that should raise an assertion failure assert
      FAILED
...
passed: 0 / pending: 0 / failed: 1 / total: 1
```

It fails, because [the _skeleton_ Schematron implementation](https://github.com/Schematron/schematron) bundled into XSpec fails to visit attributes in this case:

- [_Attribute optimization bug_](https://github.com/Schematron/schematron/issues/29)
- [_Bug related to attributes_](https://github.com/Schematron/schematron/issues/43)
- [_attribute nodes in context of schematron rule_](https://github.com/Schematron/schematron/issues/44)
- [_When using XSLT 2, Schematron ignores rules that have attributes in their context_](https://stackoverflow.com/q/40045725/11853330)

## Working around the _skeleton_ Schematron implementation bug

To make `sch:rule` work with attributes, you have to either rewrite your `@context` or fix the _skeleton_ Schematron implementation privately. See [a StackOverflow answer](https://stackoverflow.com/a/40045726/11853330).

## Using another implementation of Schematron

For longer terms, you would have to use another implementation of Schematron, because unfortunately the development of the _skeleton_ Schematron implementation has been [ceased](https://github.com/Schematron/schematron/issues/89) and there is virtually no hope of its official fixes.

For example, you can use another Schematron implementation called [SchXslt](https://github.com/schxslt/schxslt):

```console
C:\test>set "SCHEMATRON_XSLT_INCLUDE=https://github.com/schxslt/schxslt/raw/v1.7.2/core/src/main/resources/xslt/2.0/include.xsl"

C:\test>set "SCHEMATRON_XSLT_EXPAND=https://github.com/schxslt/schxslt/raw/v1.7.2/core/src/main/resources/xslt/2.0/expand.xsl"

C:\test>set "SCHEMATRON_XSLT_COMPILE=https://github.com/schxslt/schxslt/raw/v1.7.2/core/src/main/resources/xslt/2.0/compile-for-svrl.xsl"

C:\test>xspec.bat -s test.xspec
...
when a media-type attribute is not an allowed value
that should raise an assertion failure assert
...
passed: 1 / pending: 0 / failed: 0 / total: 1
```

This time the test is successful.

On Ant, specify the Schematron implementation via Ant properties:

```console
C:\test>ant -buildfile "...\build.xml" -lib "...\saxon9he.jar" -Dtest.type=s -Dxspec.xml="...\test.xspec" -Dxspec.schematron.preprocessor.step1="C:\schxslt-1.7.2-xslt-only\schxslt-1.7.2\2.0\include.xsl" -Dxspec.schematron.preprocessor.step2="C:\schxslt-1.7.2-xslt-only\schxslt-1.7.2\2.0\expand.xsl" -Dxspec.schematron.preprocessor.step3="C:\schxslt-1.7.2-xslt-only\schxslt-1.7.2\2.0\compile-for-svrl.xsl"
...
     [java] when a media-type attribute is not an allowed value
     [java] that should raise an assertion failure assert
...
     [xslt] passed: 1 / pending: 0 / failed: 0 / total: 1
```
