## Colors in Diff

<!-- https://github.com/xspec/xspec/pull/662#pullrequestreview-301002574 -->

**Result** and **Expected Result** use color variations to highlight the differences. The specific colors depend on the report's color theme. The default color theme in XSpec v3.2 is `'blackwhite'` (black text on white background), whereas earlier XSpec versions use pink and green in a theme called `'classic'`.

<details>
<summary>Details</summary>

| Color                                                                            | Meaning          | Significance                                                               |
| -------------------------------------------------------------------------------- | ---------------- | -------------------------------------------------------------------------- |
| ![same](https://placehold.jp/14/FFFFFF/000000/100x20.png?text=No%20change) (`'blackwhite'`) or ![same](https://placehold.jp/14/ceefae/000000/100x20.png?text=Green) (`'classic'`)             | Same             | These portions of nodes match each other.                                  |
| ![inner-diff](https://placehold.jp/14/FFFFFF/000000/100x20.png?text=Bold&css=%7B%22font-weight%22%3A%22bold%22%7D) (`'blackwhite'`) or ![inner-diff](https://placehold.jp/14/ffebeb/000000/100x20.png?text=Pale%20pink) (`'classic'`) | Inner difference | These nodes have the same name, but they are different somewhere _inside_. |
| ![diff](https://placehold.jp/14/000000/FFFFFF/100x20.png?text=Reverse) (`'blackwhite'`) or ![diff](https://placehold.jp/14/fcc/000000/100x20.png?text=Pink)  (`'classic'`)                | Different        | These portions are where the nodes are different.                          |

</details>

<details>
<summary>Examples in 'blackwhite' theme</summary>

### Element

![element](https://github.com/user-attachments/assets/a30b0ee4-4dcb-4170-9808-1c32c45a268e)

### Attribute

![attribute](https://github.com/user-attachments/assets/b5a72a4a-32fd-4523-8ee4-b41e3e7c76ee)

### Processing instruction

![processing instruction](https://github.com/user-attachments/assets/a542a3af-4c78-4d59-bf4b-2ac9e92fa5d9)

</details>

<details>
<summary>Examples in 'classic' theme</summary>

### Element

![element](images/diff-colors_elem.png)

### Attribute

![attribute](images/diff-colors_attr.png)

### Processing instruction

![processing instruction](images/diff-colors_pi.png)

</details>

## `Expected Result` and `Expecting`

`x:expect/@test` has dual functions depending on whether it's `xs:boolean` or not. Reflecting its duality, the right-hand side of the test result is either **Expected Result** or **Expecting**.

<details>
<summary>Details</summary>

(`$x:result` is the actual result of the tested function or template.)

| `@test`          | Left-hand side `Result`                                   | Right-hand side title | Right-hand side contents                                                                                            |
| ---------------- | --------------------------------------------------------- | --------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `xs:boolean`     | `$x:result`                                               | **Expecting**         | XPath expression in `@test`. You expected this expression to be `true` when evaluated in the context of `$x:result` |
| Not `xs:boolean` | Result of `@test` evaluated in the context of `$x:result` | **Expected Result**   | Your expected item(s). You expected `@test` to be this item(s) when evaluated in the context of `$x:result`.        |
| Does not exist   | `$x:result`                                               | **Expected Result**   | Your expected item(s). You expected `$x:result` to be this item(s).                                                 |

For the details about `@test` duality, see [Expectations](Writing-Scenarios#expectations).

</details>

<details>
<summary>Examples</summary>

- [XSpec](images/source/test-duality.xspec)
- [Tested stylesheet](images/source/test-duality.xsl)

### Test result

![Test result](https://github.com/user-attachments/assets/6b63bc23-9559-4185-a1cb-e8d572d16070)

</details>

## Difference in `XPath ... from`

<!--
	* https://stackoverflow.com/q/57253583
	* https://stackoverflow.com/q/58853810
-->

Wondering why a test fails when the contents of **Result** and **Expected Result** look exactly the same? Check out `XPath` above the contents.

<details>
<summary>Example</summary>

In this example, XSpec expects a _document_ node while the tested stylesheet generates an _element_ node.

- [XSpec](images/source/xpath-from.xspec)
- [Expected document](images/source/xpath-from.xml)
- [Tested stylesheet](images/source/xpath-from.xsl)

### Test result

![Test result](https://github.com/user-attachments/assets/d0359ef7-4108-478d-a153-a617eff0fe23)

- The expected _document_ node contains an _element_ node which is exactly the same as the _element_ node generated by the tested stylesheet.
  - That's why the contents are all green.
- Having said that, the test fails.
  - That's because a _document_ node and an _element_ node are two different node types.

You can find the node types in `XPath ... from` above the contents. Note that reflecting their mismatch, they are depicted in ![reverse](https://placehold.jp/14/000000/FFFFFF/100x20.png?text=reverse%20colors) (`'blackwhite'` theme) or ![pink](https://placehold.jp/14/fcc/000000/40x20.png?text=pink) (`'classic'` theme).

### Fix

The best way to fix the above example depends on what you actually expect the tested stylesheet to generate.

- If you expect the tested stylesheet to generate a _document_ node, fix the stylesheet to do so:

  ```xml
  <xsl:template as="document-node(element(foo))" name="my-template">
     <xsl:document>
        <foo><bar>baz</bar></foo>
     </xsl:document>
  </xsl:template>
  ```

  Note also that it's always a good practice to declare your desired node type clearly by setting `@as` in `xsl:template`.

- If you expect the tested stylesheet to generate an _element_ node, fix XSpec to expect so:

  ```xml
  <x:expect href="xpath-from.xml" label="Expect an element" select="foo" />
  ```

  Also, it is strongly recommended that you declare your desired node type clearly by setting `@as` in `xsl:template`:

  ```xml
  <xsl:template as="element(foo)" name="my-template">
     <foo><bar>baz</bar></foo>
  </xsl:template>
  ```

</details>

## Whitespace-only Text Node

Grey `\t`, `\n`, `\r` and <code>&#x2423;</code> characters represent whitespace characters in whitespace-only text nodes.

<details>
<summary>Details</summary>

<!-- https://github.com/xspec/xspec/blob/07e8a92c23152484f40ee59cde88815471f45619/src/reporter/format-utils.xsl#L264-L270 -->

| Character in whitespace-only text node | Reported as           |
| -------------------------------------- | --------------------- |
| `U+0009`                               | `\t`                  |
| `U+000A`                               | `\n`                  |
| `U+000D`                               | `\r`                  |
| `U+0020`                               | <code>&#x2423;</code> |

Note that this notation is applied only to _whitespace-only_ text nodes. It is not applied to usual text nodes containing non-whitespace characters.

XSpec handles whitespace-only text nodes in special ways. See [Whitespace-only Text Nodes](Whitespace-only-Text-Nodes) for details.

</details>

<details>
<summary>Example</summary>

- [Tested stylesheet](images/source/whitespace-only-text.xsl)
- [XSpec](images/source/whitespace-only-text.xspec)

### Test result

![Test result](images/whitespace-only-text.png)

</details>

## `<pseudo-*>`

`<pseudo-*>` elements in the reported contents such as `<pseudo-attribute>`, `<pseudo-map>`, etc. represent complex results that cannot be expressed directly.

<details>
<summary>Details</summary>

| `<pseudo-*>`              | Item                                                                |
| ------------------------- | ------------------------------------------------------------------- |
| `<pseudo-array>`          | `array(*)`                                                          |
| `<pseudo-atomic-value>`   | `xs:anyAtomicType`                                                  |
| `<pseudo-attribute>`      | `attribute()`                                                       |
| `<pseudo-element>`        | `element()`                                                         |
| `<pseudo-function>`       | `function(*)`                                                       |
| `<pseudo-map>`            | `map(*)`                                                            |
| `<pseudo-namespace-node>` | `namespace-node()`                                                  |
| `<pseudo-other>`          | This item cannot be expressed by the current XSpec reporting system |

</details>

## `result-*.xml` (only on XSpec v2.2.0 or earlier)

When reporting results of large documents, they get output as separate XML files (`result-*.xml`) rather than embedded directly in the report HTML.

You can inspect the results by clicking their links in the report HTML.

If you are running XSpec on Oxygen, the separate XML files may be deleted after running your tests. In that case, duplicate the built-in **Run XSpec Test** transformation scenario and set [`clean.output.dir`](Running-With-Ant#Ant-Properties) = `false` in the **Parameters** tab. Run it instead of the built-in **Run XSpec Test** transformation scenario. The link in HTML may be still broken, but the XML files should be found in `xspec` folder relative to the XSpec file.

<details>
<summary>Example</summary>

- [Tested stylesheet](images/source/too-many-nodes.xsl)
- [XSpec](images/source/too-many-nodes.xspec)

### Test result

![Test result](images/too-many-nodes.gif)

</details>
