Attribute values in user content (such as `x:param` and `x:context`) work as [AVT](https://www.w3.org/TR/xslt20/#attribute-value-templates).

Depending on your purpose, you can use an expression:

```xml
<x:param name="base-uri" select="'http://www.example.com/'" />

<x:scenario label="when using expression in attribute">
   <x:call function="my:func">
      <!-- Will be resolved as <option file="http://www.example.com/dir/file.txt" /> -->
      <x:param>
         <option file="{$base-uri}dir/file.txt" />
      </x:param>
   </x:call>
   ...
</x:scenario>
```

or you may need to escape (i.e. double) the curly braces:

```xml
<x:scenario label="when escaping curly braces in attribute">
   <!-- Will be resolved as <element path="/Q{http://www.example.com}foo" /> -->
   <x:context>
      <element path="/Q{{http://www.example.com}}foo" />
   </x:context>
   ...
</x:scenario>
```
