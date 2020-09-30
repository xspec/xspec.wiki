You can use the `@select` attribute on `x:param`, `x:variable`, `x:context` and `x:expect` elements to select a specific node:

```xml
<x:scenario label="When passing a node to function get-child-element-name">
   <x:call function="eg:get-child-element-name">
      <x:param select="/a/b">
         <a>
            <b>
               <c>Text</c>
            </b>
         </a>
      </x:param>
   </x:call>

   <x:expect label="it should return the name of the child element" select="'c'" />
</x:scenario>
```

In this case, the function parameter is `<b><c>Text</c></b>` (type `element(b)`). Also note that the [whitespace-only text nodes](Whitespace-only-Text-Nodes) are discarded.

If you specify no `@select`

```xml
<x:scenario label="When passing a node to function get-child-element-name">
   <x:call function="eg:get-child-element-name">
      <x:param>
         <a>
            <b>
               <c>Text</c>
            </b>
         </a>
      </x:param>
   </x:call>

   <x:expect label="it should return the name of the child element" select="'b'" />
</x:scenario>
```

the parameter is `<a><b><c>Text</c></b></a>` (type `element(a)`).

If you want to specify the document node, specify so in `@select`

```xml
<x:scenario label="When passing a node to function get-child-element-name">
   <x:call function="eg:get-child-element-name">
      <x:param select="/">
         <a>
            <b>
               <c>Text</c>
            </b>
         </a>
      </x:param>
   </x:call>

   <x:expect label="it should return the name of the child element" select="'a'" />
</x:scenario>
```

and then the parameter is a document node containing `<a><b><c>Text</c></b></a>` (type `document-node(element(a))`). Specifying `select="self::document-node()"` also results in the same parameter.
