_This page pertains to XSpec v2.3.2 and earlier. When using v3.0.3 and later, you will not see the failures in the example below and do not need a workaround._

## Schematron fails to visit attributes when running XSpec v2.3.2 and earlier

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

To make `sch:rule` work with attributes, you have to either rewrite your `@context` or fix the _skeleton_ Schematron implementation privately. See [a StackOverflow answer](https://stackoverflow.com/a/40045726/11853330). Unfortunately, the development of the _skeleton_ Schematron implementation has been [ceased](https://github.com/Schematron/schematron/issues/89) and there is virtually no hope of its official fixes.

Alternatively, use another implementation of Schematron, following instructions in [Using SchXslt with XSpec v2.3.2 and earlier](Using-Another-Implementation-of-Schematron#using-schxslt-with-xspec-v232-and-earlier).
