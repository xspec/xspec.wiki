## Comparing the actual result and the expected result containing whitespace-only text nodes

When XSpec compares the actual result and the expected result, all nodes are considered as significant. Whitespace-only text nodes are _not_ ignored.

tested.xsl (Note that the constructed `body` element will have no whitespace-only text nodes (unless it is serialized with indentation and then reloaded).)

```xsl
<xsl:stylesheet exclude-result-prefixes="#all" version="3.0"
   xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
   <xsl:template as="element(body)" name="construct-body">
      <body>
         <p>abc</p>
      </body>
   </xsl:template>
</xsl:stylesheet>

```

expected.xml (Note that this `body` element was serialized with indentation.)

```xml
<body>
   <p>abc</p>
</body>
```

test.xspec

```xml
<x:description stylesheet="tested.xsl" xmlns:x="http://www.jenitennison.com/xslt/xspec">
   <x:scenario label="Calling body constructor template">
      <x:call template="construct-body" />
      <x:expect label="Expect body" href="expected.xml" select="body" />
   </x:scenario>
</x:description>
```

The result of this `x:expect` is Failure, because of differences between the actual result (`<body><p>abc</p></body>`) and the expected result (`<body>&#x0A;&#x20;&#x20;&#x20;<p>abc</p>&#x0A;</body>`).

Whitespace-only text nodes in the comparison report are represented as [grey `\t`, `\n`, `\r` and `␣` characters](Understanding-Test-Results#whitespace-only-text-node).

## Loading user-specified content containing whitespace-only text nodes

By default, XSpec discards whitespace-only text nodes when loading user-specified content such as `x:param`.

In this example

```xml
<x:param name="p">
  <span>&#x09;&#x0A;&#x0D;&#x20;</span>
</x:param>
```

`$p` is not `&#x0A;&#x20;&#x20;<span>&#x09;&#x0A;&#x0D;&#x20;</span>&#x0A;` but `<span/>`.

XSpec keeps a whitespace-only text node intact only when one of the following conditions is met:

- Its nearest ancestor element with `@xml:space` has `@xml:space="preserve"`. For example,

  ```xml
  <x:context xml:space="preserve"><span>&#x09;&#x0A;&#x0D;&#x20;</span></x:context>
  ```

- Its parent element name is specified in `/x:description/@preserve-space`. For example,

  ```xml
  <x:description preserve-space="code pre">
  ...
    <x:param>
      <pre>&#x09;&#x0A;&#x0D;&#x20;</pre>
    </x:param>
  ```

- Its parent element is `x:text`. For example,

  ```xml
  <x:expect label="Expects a whitespace-only text node">
    <x:text>&#x09;&#x0A;&#x0D;&#x20;</x:text>
  </x:expect>
  ```

- It's in a document loaded via `@href`. For example,

  ```xml
  <x:param href="space.xml" />
  ```

## Controlling Whitespace-only Text Nodes Loaded via `@href`

XSpec keeps whitespace-only text nodes intact when they are in a document loaded via `@href`. You may want to remove some or all of them. There is more than one way to do it.

### Remove whitespace-only text nodes after loading a document

You can write a [test helper](Integrating-Your-Own-Test-Helpers) function and use it in `@select`. For example, see [`tutorial/helper/ws-only-text/`](https://github.com/xspec/xspec/tree/master/tutorial/helper/ws-only-text).

### Remove whitespace-only text nodes transparently at a lower level

You can use a Saxon-specific URI query parameter, `strip-space`. For example,

```xml
<x:param href="space.xml?strip-space=yes" />
```

By default, Saxon-specific URI query parameters including `strip-space` are not recognized. To enable the query parameters, you need to enable a Saxon-specific configuration option, [`RECOGNIZE_URI_QUERY_PARAMETERS`](https://www.saxonica.com/documentation/index.html#!configuration/config-features). To configure Saxon-specific configuration options, you can use `SAXON_CUSTOM_OPTIONS` environment variable (for command line) or `saxon.custom.options` (for Ant). For example,

- Command line

  Linux/macOS

  ```shell
  export SAXON_CUSTOM_OPTIONS=--recognize-uri-query-parameters:true
  ```

  Windows

  ```winbatch
  set SAXON_CUSTOM_OPTIONS=--recognize-uri-query-parameters:true
  ```

- Ant

  ```shell
  ant ... -Dsaxon.custom.options=--recognize-uri-query-parameters:true ...
  ```

Unfortunately the `RECOGNIZE_URI_QUERY_PARAMETERS` option (`--recognize-uri-query-parameters` command line parameter) does not work side by side with [XML Catalog](XML-Catalog-support). When XML Catalog support is enabled, Saxon does not recognize the `strip-space` query parameter.
