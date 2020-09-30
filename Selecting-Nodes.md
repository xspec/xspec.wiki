You can use `@select` on `x:context`, `x:expect`, `x:param` and `x:variable` elements to select specific nodes in embedded XML or external XML.

### Selecting nodes in embedded XML

If you specify `@select` with embedded XML, it is evaluated in a document node of embedded XML:

```xml
<x:param name="p" select="a/b">
   <a>
      <b>
         <c>Text</c>
      </b>
   </a>
</x:param>
```

- `$p` is `<b><c>Text</c></b>`. ([Whitespace-only text nodes](Whitespace-only-Text-Nodes) are discarded.)
- `$p instance of element(b)` is true.
- `root($p) instance of document-node(element(a))` is true.
- `root($p)/a/b is $p` is true.
- `base-uri($p)` is undefined.

Specifying no `@select` implies `select="child::node()"`:

```xml
<x:param name="p">
   <a>
      <b>
         <c>Text</c>
      </b>
   </a>
</x:param>
```

- `$p` is `<a><b><c>Text</c></b></a>`. ([Whitespace-only text nodes](Whitespace-only-Text-Nodes) are discarded.)
- `$p instance of element(a)` is true.
- `root($p) instance of document-node(element(a))` is true.
- `root($p)/child::node() is $p` is true.
- `base-uri($p)` is undefined.

If you want to specify the document node, specify so in `@select`:

```xml
<x:param name="p" select="/">
   <a>
      <b>
         <c>Text</c>
      </b>
   </a>
</x:param>
```

- `$p` is a document node containing `<a><b><c>Text</c></b></a>`. ([Whitespace-only text nodes](Whitespace-only-Text-Nodes) are discarded.)
- `$p instance of document-node(element(a))` is true.
- `root($p) is $p` is true.
- `base-uri($p)` is undefined.

Specifying `select="self::document-node()"` also results in the same result.

### Selecting nodes in external XML (`@href`)

If you specify `@select` with external XML (`@href`), it is evaluated in a document node of external XML:

external.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<a>
   <b>
      <c>Text</c>
   </b>
</a>
```

XSpec

```xml
<x:param name="p" select="a/b" href="external.xml" />
```

- `$p` is `<b>&#x0A;&#x20;&#x20;&#x20;&#x20;&#x20;&#x20;<c>Text</c>&#x0A;&#x20;&#x20;&#x20;</b>`. ([Whitespace-only text nodes](Whitespace-only-Text-Nodes) are intact.)
- `$p instance of element(b)` is true.
- `root($p) instance of document-node(element(a))` is true.
- `root($p)/a/b is $p` is true.
- `base-uri($p)` is `xs:anyURI('.../external.xml')`.

If you specify no `@select`, the document node is selected:

```xml
<x:param name="p" href="external.xml" />
```

- `$p` is a document node containing `<a>&#x0A;&#x20;&#x20;&#x20;<b>&#x0A;&#x20;&#x20;&#x20;&#x20;&#x20;&#x20;<c>Text</c>&#x0A;&#x20;&#x20;&#x20;</b>&#x0A;</a>`. ([Whitespace-only text nodes](Whitespace-only-Text-Nodes) are intact.)
- `$p instance of document-node(element(a))` is true.
- `root($p) is $p` is true.
- `base-uri($p)` is `xs:anyURI('.../external.xml')`.
