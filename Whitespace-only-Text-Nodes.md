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

By default, Saxon-specific URI query parameters including `strip-space` are not recognized. To enable the query parameters, you need to enable a Saxon-specific configuration option, `RECOGNIZE_URI_QUERY_PARAMETERS`. To configure Saxon-specific configuration options, you can use `SAXON_CUSTOM_OPTIONS` environment variable (for command line) or `saxon.custom.options` (for Ant). For example,

Linux/macOS

```shell
export SAXON_CUSTOM_OPTIONS=--recognize-uri-query-parameters:true
```

Windows

```winbatch
set SAXON_CUSTOM_OPTIONS=--recognize-uri-query-parameters:true
```

Unfortunately the `RECOGNIZE_URI_QUERY_PARAMETERS` option does not work side by side with [XML Catalog](XML-Catalog-support). When XML Catalog support is enabled, Saxon does not recognize the `strip-space` query parameter.
