## Contents

- [Introduction](#introduction)
- [Matching Scenarios](#matching-scenarios)
- [Function Scenarios](#function-scenarios)
- [Named Template Scenarios](#named-template-scenarios)
- [Expectations](#expectations)
- [Nesting Scenarios](#nesting-scenarios)
- [Focusing Your Efforts](#focusing-your-efforts)
- [Global Parameters](#global-parameters)
- [Global Context Item](#global-context-item)
- [XSpec Variables](#xspec-variables)
- [Selecting Nodes](#selecting-nodes)
- [Attribute Value Templates](#attribute-value-templates)
- [Text Value Templates](#text-value-templates)

## Introduction

The description of the behaviour of a stylesheet lives within an XSpec document, which should adhere to the [XSpec RELAX NG schema](https://github.com/xspe/xspec/blob/master/src/schemas/xspec.rnc). All elements are in the `http://www.jenitennison.com/xslt/xspec` namespace, which is bound to `x` in these examples.

The document element is a `x:description` element, whose `stylesheet` attribute holds a relative URI pointing to the stylesheet that the XSpec document describes. <!-- You can also specify: -->

  <!-- * a `version` attribute that gives the version of the stylesheet the XSpec document describes -->
  <!-- * a `xslt-version` attribute that gives the version of XSLT the stylesheet uses; if you don't specify it, this defaults to `2.0` (`3.0` on XSpec v2.0+) -->

The `x:description` element contains a number of `x:scenario` elements, each of which describes a particular scenario that's being tested. Each `x:scenario` element has a `label` attribute that describes the scenario in human language. For example:

```xml
<x:scenario label="when processing a para element">
   ...
</x:scenario>
```

Scenarios fall into four main types:

- [matching scenarios](#matching-scenarios) describe the result of applying templates to a node in a particular mode (and with particular parameters)
- [function scenarios](#function-scenarios) describe the results of calling a particular function with particular arguments
- [named template scenarios](#named-template-scenarios) describe the results of calling a particular named template with particular parameters
- Schematron scenarios, covered in [Writing Scenarios for Schematron](Writing-Scenarios-for-Schematron)

## Matching Scenarios

Matching scenarios hold a `x:context` element that describes a node to apply templates to. The context can be supplied in two main ways:

- you can point to a node in an existing document by giving the document URI in the `href` attribute and, if you want, selecting a particular node by putting a path in the `select` attribute
- you can embed XML within the `x:context` element; the content becomes the context node, although you can also select a node within that XML using the `select` attribute

The first method is useful if you already have example XML documents that you want to use as the basis of your testing. For example:

```xml
<x:scenario label="when processing a para element">
   <x:context href="source/test.xml" select="/doc/body/p[1]" />
   ...
</x:scenario>
```

The second method is related to the concept of a <a href="http://en.wikipedia.org/wiki/Mock_object" target="_blank">mock object</a>: it is an example of some XML which you have created simply for testing purposes. The XML might not be legal; it only needs to have the attributes or content necessary for the particular behaviour that needs to be tested. For example:

```xml
<x:scenario label="when processing a para element">
   <x:context>
      <para>...</para>
   </x:context>
   ...
</x:scenario>
```

A big difference between the methods lies in how [whitespace-only text nodes](Whitespace-only-Text-Nodes) are handled. With the first method (`x:context/@href`), whitespace-only text nodes are kept. With the second method (`x:context/node()`), whitespace-only text nodes are discarded.

The `x:context` element can also have a `mode` attribute that supplies the mode to apply templates in:

```xml
<x:scenario label="when processing a para element in 'shortdesc' mode">
   <x:context mode="shortdesc">
      <para>...</para>
   </x:context>
   ...
</x:scenario>
```

The `x:param` element in `x:context` supplies a parameter to apply templates with:

```xml
<x:scenario label="when processing a para element with an 'indent' parameter">
   <x:context>
      <x:param name="indent" select="'2'" />
      <para>...</para>
   </x:context>
   ...
</x:scenario>
```

`x:param` can also have a `tunnel` attribute to indicate a tunnel parameter:

```xml
<x:scenario label="when processing a para element with a tunnel 'indent' parameter">
   <x:context>
      <x:param name="indent" select="'2'" tunnel="yes" />
      <para>...</para>
   </x:context>
   ...
</x:scenario>
```

## Function Scenarios

Function scenarios hold a `x:call` element with a `function` attribute whose content is a qualified name of the function you want to call. The `x:call` element should hold `x:param` elements, one for each of the arguments to the function.

The `x:param` elements can specify node values in the same way as the [`x:context` element](#matching-scenarios) gets set, or simply by giving a `select` attribute which holds an XPath that specifies the value. You can specify a `position` attribute for each of the `x:param` elements; if you don't, the order in which they're specified will determine the order in which they're given in the function call. For example:

```xml
<x:scenario label="when capitalising a string">
   <x:call function="eg:capital-case">
      <x:param select="'an example string'" />
      <x:param select="true()" />
   </x:call>
   ...
</x:scenario>
```

will result in the function call `eg:capital-case('an example string', true())`, as will the following:

```xml
<x:scenario label="when capitalising a string">
   <x:call function="eg:capital-case">
      <x:param select="true()" position="2" />
      <x:param select="'an example string'" position="1" />
   </x:call>
   ...
</x:scenario>
```

Like [`x:context` element](#matching-scenarios), you can use `@href` and `@select` attributes and embed XML within `x:param`.

## Named Template Scenarios

Named template scenarios are similar to [function scenarios](#function-scenarios) except that

- the `x:call` element takes a `template` attribute rather than a `function` attribute
- the `x:param` elements within `x:call` must have a `name` attribute that supplies the name of the parameter

For example:

```xml
<x:scenario label="when capitalising a string">
   <x:call template="capital-case">
      <x:param name="input-string" select="'an example string'" />
      <x:param name="each-word" select="true()" />
   </x:call>
   ...
</x:scenario>
```

Optionally you can provide a context item (`x:context` element) in which the named template is called:

```xml
<x:scenario label="Creating a two-column table when the context node is a 'data' element containing three 'value' elements">
   <x:context>
      <data>
         <value>A</value>
         <value>B</value>
         <value>C</value>
      </data>
   </x:context>
   <x:call template="createTable" />
      <x:param name="cols" select="2" />
   </x:call>
   ...
</x:scenario>
```

## Expectations

Each scenario can have one or more "expectations": things that should be true of the result of the function or template invocation described by the scenario. Each expectation is specified with an `x:expect` element. The `label` attribute on the `x:expect` element gives a human-readable description of the expectation.

There are three ways of describing expectations in `x:expect`:

- Describe only the expected result.
  - XSpec compares it with the actual result.
- Describe the expected result and filter the actual result.
  - XSpec compares the described expected result with the filtered actual result.
- Describe an `xs:boolean` XPath expression.
  - Your XPath expression determines whether the test is Success (`xs:boolean` true) or Failure (`xs:boolean` false).

### Describing only the expected result

If you describe only the expected result, XSpec compares it with the actual result. If they are deep-equal, the test is Success.

You can use `@select`, embedded XML and `@href` (external XML) to describe the expected result:

- Only `@select`

  ```xml
  <x:scenario label="when calling a template">
     <x:call template="generate-strings" />
     <x:expect
        label="the result should be a sequence of two strings"
        select="'foo', 'bar'" />
  </x:scenario>
  ```

- Embedded XML

  ```xml
  <x:scenario label="when calling a template">
     <x:call template="generate-element" />
     <x:expect label="the result should be a foo element containing a bar element">
        <foo>
           <bar />
        </foo>
     </x:expect>
  </x:scenario>
  ```

- `@href`

  ```xml
  <x:scenario label="when calling a template">
     <x:call template="generate-doc" />
     <x:expect
        label="the result should be the same as expected.xml"
        href="expected.xml" />
  </x:scenario>
  ```

- Embedded XML and `@select`

  ```xml
  <x:scenario label="when calling a template">
     <x:call template="generate-attribute" />
     <x:expect
        label="the result should be a foo attribute whose value is bar"
        select="e/@* treat as attribute(foo)">
        <e foo="bar" />
     </x:expect>
  </x:scenario>
  ```

  Note that you must be careful writing `@select`. In this example, if you write `select="e/@bar"` and the tested template generates an empty sequence, then the test is Success because `@select` is also an empty sequence.

- `@href` and `@select`

  ```xml
  <x:scenario label="when calling a template">
     <x:call template="generate-element" />
     <x:expect
        label="the result should be the same as the bar element in expected.xml"
        href="expected.xml"
        select="foo/bar => exactly-one()" />
  </x:scenario>
  ```

  Note that you must be careful writing `@select`. In this example, if you write `select="foo/bar"` when `expected.xml` does not have the specified `bar` element and the tested template generates an empty sequence, then the test is Success because `@select` is also an empty sequence.

### Describing the expected result and filter the actual result

If you want to test only some portions of the actual result, you can filter the actual result with `@test`. XSpec evaluates `@test` and compares its evaluation result with the expected result. If they are deep-equal, the test is Success.

Even when `@test` is used, the way of describing the expected result is still the same as [describing only the expected result](#describing-only-the-expected-result).

For example:

```xml
<x:scenario label="when creating a table with two columns containing three values">
   <x:call template="createTable">
      <x:param name="nodes">
         <value>A</value>
         <value>B</value>
         <value>C</value>
      </x:param>
      <x:param name="cols" select="2" />
   </x:call>
   <x:expect
      label="the table should have two columns"
      test="/table/colgroup/col => count()"
      select="2" />
   <x:expect
      label="the first row should contain the first two values as described in this embedded XML"
      test="/table/tbody/tr[1]">
      <tr>
         <td>A</td>
         <td>B</td>
      </tr>
   </x:expect>
   <x:expect
      label="the second row should be the same as the third row in expected.xml"
      test="/table/tbody/tr[2]"
      href="expected.xml"
      select="/html/body/table/tbody/tr[3]" />
</x:scenario>
```

Note that `@test` must _not_ be an instance of `xs:boolean`. If `@test` is an instance of `xs:boolean`, then `x:expect` is considered to be [expressing the boolean test result](#describing-an-xsboolean-xpath-expression) and any other factors in `x:expect` are ignored. For example,

```xml
<x:scenario label="Calling a function">
   <x:call function="eg:func" />
   <x:expect
      label="should return false??"
      test="$x:result"
      select="false()" />
</x:scenario>
```

This test is Success when the tested function returns `true()`, whatever you write in `@select`.

### Describing an `xs:boolean` XPath expression

Sometimes you may want to determine Success or Failure by yourself instead of letting XSpec compare the expected result with the actual result. In that case, describe an `xs:boolean` XPath expression in `@test` and do not describe the expected result anywhere else in `x:expect`. Then your XPath expression determines whether the test is Success (`xs:boolean` true) or Failure (`xs:boolean` false).

For example:

```xml
<x:scenario label="when creating a table">
   <x:call template="createTable" />
   <x:expect
      label="its width should be greater than 100"
      test="/table/@width > 100" />
</x:scenario>
```

#### Describing an `xs:boolean` XPath expression in `@test` is error prone

The boolean usage of XSpec `@test` does _not_ work like XSLT `xsl:if/@test`:

- The boolean usage of XSpec `@test` must be an instance of `xs:boolean`. The other types including an empty sequence are not considered as the boolean usage.
- XSLT `xsl:if/@test` takes the [effective boolean value](https://www.w3.org/TR/xpath-30/#dt-ebv).

For example:

```xml
<x:scenario label="when creating a table">
   <x:call template="createTable" />
   <x:expect
      label="its width should be greater than 100"
      test="/table/@width gt 100" />
</x:scenario>
```

This test will be Success when the `createTable` template generates no `@width`, because `@test` is evaluated to be an empty sequence and you did not describe the expected result anywhere else in `x:expect` (i.e. you expect an empty sequence).

See also [this example](https://github.com/expath/xspec/issues/5).

### Ignoring some portions (`...`) in the expected result

When comparing the actual result with the expected result, `...` (three dots) in an element or attribute value within the expected XML means that the corresponding portions aren't compared.

For example, if the actual result is

```xml
<p>A sample para</p>
```

and the expected result is given as

```xml
<p>...</p>
```

then they match. If the expected result is

```xml
<p>Some other para</p>
```

then they don't.

For more examples of the three dot feature, see the test [scenarios](https://github.com/xspec/xspec/blob/master/test/end-to-end/cases/three-dots.xspec) and their [results](http://htmlpreview.github.io/?https://github.com/xspec/xspec/blob/master/test/end-to-end/cases/expected/stylesheet/three-dots-result.html).

### Accessing the raw actual result (`$x:result`) in `@test`

In `@test`, you can use the variable `$x:result` to access the actual result as is (i.e. the raw result of calling the function or the template, or of applying the template rule).

### Context node (`.`) in `@test`

If the actual result is a sequence of nodes except attribute and namespace nodes, it is wrapped in a document node and this document node is set as the context node (`.`) of the XPath expression in `@test`.

The most notable differences between `.` and [`$x:result`](#accessing-the-raw-actual-result-xresult-in-test) are

- Nodes in `.` always have tree relationship. Items in `$x:result` do not always have a common root.
- Adjacent text nodes in `.` are always combined. It doesn't happen in `$x:result` unless it happened within the tested stylesheet.

For example, with this stylesheet and XSpec, all `x:expect` tests are Success:

Stylesheet

```xml
<xsl:template name="multiple-elements" as="element()+">
   <foo />
   <bar />
</xsl:template>

<xsl:template name="multiple-text-nodes" as="text()+">
   <xsl:text>foo</xsl:text>
   <xsl:value-of select="'bar'" />
</xsl:template>
```

XSpec

```xml
<x:scenario label="generate multiple elements">
   <x:call template="multiple-elements" />
   <x:expect
      label="the first child element is followed by a bar element, when the actual result is wrapped in a document node"
      test="element()[1]/following-sibling::element()">
      <bar />
   </x:expect>
   <x:expect
      label="the first item in the raw actual result is an element followed by no nodes"
      test="
         ($x:result[1] treat as element())/following-sibling::node()
         => empty()" />
</x:scenario>

<x:scenario label="generate multiple text nodes">
   <x:call template="multiple-text-nodes" />
   <x:expect
      label="only one child text node exists, when the actual result is wrapped in a document node"
      test="text() => count()"
      select="1" />
   <x:expect
      label="Two text nodes exist in the raw actual result"
      test="$x:result/self::text() => count()"
      select="2" />
</x:scenario>
```

#### Context node (`.`) is not always available in `@test`

Note that depending on the actual result, the context node (`.`) in `@test` may not always exist and may be different from what you expect. In `@test`, if you like to inspect the actual result as is, you must use [`$x:result`](#accessing-the-raw-actual-result-xresult-in-test) instead of the context node (`.`).

The context node (`.`) in `@test` is available only on XSLT. On XQuery, `@test` is evaluated without any context item.

## Nesting Scenarios

You can nest scenarios inside each other. The nested scenarios inherit the context or call from its ancestor scenarios. All the scenarios in a particular tree have to be of the same type (matching, function or named template). Usually only the lowest level of the scenarios will contain any expectations. Here's an example:

```xml
<x:scenario label="when creating a table">
   <x:call template="createTable" />
   <x:scenario label="holding three values">
      <x:call>
         <x:param name="nodes">
            <value>A</value>
            <value>B</value>
            <value>C</value>
         </x:param>
      </x:call>
      <x:scenario label="in two columns">
         <x:call>
            <x:param name="cols" select="2" />
         </x:call>
         <x:expect
            label="the table should have two columns"
            test="/table/colgroup/col => count()"
            select="2" />
         <x:expect
            label="the first row should contain the first two values"
            test="/table/tbody/tr[1]">
            <tr>
               <td>A</td>
               <td>B</td>
            </tr>
         </x:expect>
      </x:scenario>
      ... other scenarios around creating tables with three values (with different numbers of columns) ...
   </x:scenario>
   ... other scenarios around creating tables ...
</x:scenario>
```

When you create scenarios like this, the labels of the nested scenarios are concatenated to create the label for the scenario. In the above example, the third scenario has the label "when creating a table holding three values in two columns".

## Focusing Your Efforts

XSpec descriptions can get quite large, which can mean that running the tests takes some time. There are three ways of dealing with this.

First, you can import other XSpec description documents into your main one using `x:import`. The `href` attribute holds the location of the imported document. All the scenarios from the referenced document are imported into this one, and will be run when you execute it. For example:

```xml
<x:import href="other_xspec.xml" />
```

It helps if the imported XSpec description documents can stand alone; this enables you to perform a subset of the tests. To work effectively, you'll want the imported XSpec description documents to cover the same stylesheet as the main one, or a stylesheet module that's included or imported into that stylesheet.

Second, you can mark any scenario or expectation as "pending" by wrapping them within a `x:pending` element or adding a `pending` attribute to the `x:scenario` element. When the tests are run, any pending scenarios or expectations aren't tested (though they still appear, greyed out, in the test report). The `x:pending` element can have a `label` attribute to describe why the particular description is pending; for example it might hold "TODO". If you use the `pending` attribute, its value should give the reason the tests are pending. For example:

```xml
<x:pending label="no support for block elements yet">
   <x:scenario label="when processing a para element">
      <x:context>
         <para>...</para>
      </x:context>
      <x:expect label="it should produce a p element">
         <p>...</p>
      </x:expect>
   </x:scenario>
</x:pending>
```

or:

```xml
<x:scenario pending="no support for block elements yet" label="when processing a para element">
   <x:context>
      <para>...</para>
   </x:context>
   <x:expect label="it should produce a p element">
      <p>...</p>
   </x:expect>
</x:scenario>
```

Third, you can mark any scenario as having the current "focus" by adding a `focus` attribute to a `<x:scenario>` element. Effectively, this marks every _other_ scenario as "pending", with the label given as the value of the `focus` attribute. For example:

```xml
<x:scenario focus="getting capitalisation working" label="when capitalising a string">
   <x:call function="eg:capital-case">
      <x:param select="'an example string'" />
      <x:param select="true()" />
   </x:call>
   <x:expect label="it should capitalise every word in the string" select="'An Example String'" />
</x:scenario>
```

Using focus is a good way of working through one particular scenario, but once your code is working with that scenario, you should always test all the others again, just in case you've broken something else.

## Global Parameters

You can put `x:param` elements at the top level of the XSpec description document (as a child of the `x:description` element). These effectively override any global parameters or variables that you have declared in your stylesheet. They are set in just the same way as setting parameters when testing [named templates](#named-template-scenarios) or [functions](#function-scenarios).

With the current implementation, it isn't possible to have different scenarios use different values for global parameters. Testing is made easier if you declare local parameters on any templates or functions that use global parameters; these can default to the value of the global parameter, but be set explicitly when testing. For example, if `$tableClass` is a global parameter, you might do the following to enable the full testing of the `createTable` template:

```xml
<xsl:template name="createTable">
   <xsl:param name="nodes" as="node()+" required="yes" />
   <xsl:param name="cols" as="xs:integer" required="yes" />
   <xsl:param name="tableClass" as="xs:string" select="$tableClass" />
   ...
</xsl:template>
```

## Global Context Item

The global context item is absent (the global `.` is absent) during the test:

- [Named templates](#named-template-scenarios) are called without a context item if you don't provide `x:context`.
- Global parameters and global variables in your stylesheet are always evaluated without a context item.

For example, in this stylesheet

```xml
<xsl:stylesheet ...>
   <xsl:param name="p" select="foo" />
   <xsl:variable name="v" select="base-uri()" />
```

`$p` and `$v` rely on the global context item. Testing this stylesheet does not work (the test will be terminated prematurely), because `.` is absent when evaluating `@select` of `$p` and `$v` during the test. You need to override `$p` and `$v` with global `x:param` and `x:variable`:

```xml
<x:description ...>
   <x:param name="p" href="source-document.xml" select="foo" />
   <x:variable name="v" href="source-document.xml" select="base-uri()" />

   <x:scenario ...>
```

Alternatively, you may want to refactor your stylesheet so that the global context item is always accessed indirectly as a single global variable and then your XSpec can override it with a global `x:variable`. See [`tutorial/global-context-item/`](https://github.com/xspec/xspec/tree/master/tutorial/global-context-item).

## XSpec Variables

You can define variables that are specific to your XSpec description document, as opposed to overrides of variables in the code you are testing. Reasons for using XSpec variables can include reusing data within the XSpec file and naming intermediate results for clarity.

To define an XSpec variable, use the `x:variable` element as a child of `x:description` or `x:scenario`. Each variable has a required `name` attribute. Consider putting XSpec variable names in your own namespace, although doing so is not required. To specify a data type, use the optional `as` attribute.

Define the value of the variable using one of these approaches:

- Use the `select` attribute alone to provide an XPath expression that specifies the value
- Use attributes `href` and, optionally, `select` to point to a node in an existing document
- Embed XML within the `x:variable` element
- Embed XML within the `x:variable` element and select a node within that XML using the `select` attribute

Here are some examples of variable definitions, assuming you have bound a namespace to the prefix `myv`.

```xml
<x:variable name="myv:mystring" select="'text'" as="xs:string" />
<x:variable name="myv:mydoc" href="mydoc.xml" as="document-node()?" />
<x:variable name="myv:mysections" href="mydoc.xml" select="//section" as="element()*" />
<x:variable name="myv:mypara" as="element(p)">
   <p><span>text</span></p>
</x:variable>
<x:variable name="myv:myspan" select="//span" as="element(span)">
   <p><span>text</span></p>
</x:variable>
```

After defining a variable, you can refer to it by name (prefixed with `$`) in XPath expressions in the same XSpec file. Valid locations where you can refer to XSpec variables include:

- `select` attribute in `x:context`, `x:param`, `x:expect`, and `x:variable`
- `test` attribute in `x:expect`
- An [attribute value template](#attribute-value-templates) in user content, such as `<x:context><mycontext role="{$myv:myvariable}" /></x:context>`
- A [text value template](#text-value-templates) in user content, such as `<x:context><x:text expand-text="yes">{$myv:myvariable}</x:text></x:context>`

Here is an example showing several references to XSpec variables. The example assumes you have declared namespaces (with prefixes `my` for code, `myv` for XSpec variables, and `db` for elements in the XML content), defined the `my:select-figure` function, and created a suitable `mydoc.xml` XML document with a section containing several child `figure` elements.

```xml
<x:scenario label="select-figure function">
   <x:variable name="myv:topic" as="element(db:section)"
      href="mydoc.xml" select="//db:section[@xml:id = 'topicwithimages']" />
   <x:scenario label="with one nonempty argument">
      <x:call function="my:select-figure">
         <x:param select="$myv:topic" />
         <x:param select="''" />
      </x:call>
      <x:variable name="myv:last-figure" as="element(db:figure)"
         select="($myv:topic/db:figure)[last()]" />
      <x:expect label="selects the last figure in the section"
         test="deep-equal($x:result, $myv:last-figure)" />
   </x:scenario>
   <x:scenario label="with two nonempty arguments">
      <x:variable name="myv:sample-id" select="'scatterplot'" as="xs:string" />
      <x:call function="my:select-figure">
         <x:param select="$myv:topic" />
         <x:param select="$myv:sample-id" />
      </x:call>
      <x:expect label="selects the figure with specified ID"
         select="$myv:topic/db:figure[@xml:id = $myv:sample-id]" />
   </x:scenario>
</x:scenario>
```

Due to inheritance, you can refer to any XSpec variables that are defined in the same scenario, an ancestor scenario, or at the top level.

## Selecting Nodes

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

## Attribute Value Templates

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

## Text Value Templates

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
