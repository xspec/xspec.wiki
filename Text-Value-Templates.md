Just like XSLT 3.0's [Text Value Templates](https://www.w3.org/TR/xslt-30/#text-value-templates), `{ }` in user content (such as `x:param` and `x:context`) can be evaluated dynamically.

Enabling/disabling TVT is controlled by `@expand-text` (or `@x:expand-text` within user content). For example:

```xml
<x:context expand-text="yes">
   <test>{1 to 9}</test>
</x:context>
```

```xml
<x:context>
   <test x:expand-text="yes">{1 to 9}</test>
</x:context>
```

In both cases, `<test>` is expanded:

```xml
<test>1 2 3 4 5 6 7 8 9</test>
```

(`@x:expand-text` is removed.)
