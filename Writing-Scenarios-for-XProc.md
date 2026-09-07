## Writing Tests for XProc
XSpec tests for XProc are written in an XML document that adheres to the RelaxNG schema [xspec.rnc](https://github.com/xspec/xspec/blob/main/src/schemas/xspec.rnc).

## x:description
The root element of a test file is `x:description`.

To test an XProc pipeline, the `x:description` element must have the `@xproc` attribute, which specifies the path to the XProc file to test. For example:

```xml
<x:description xmlns:x="http://www.jenitennison.com/xslt/xspec"
               xproc="filename.xpl">
```

## x:scenario
Tests are defined using `x:scenario` elements. Each scenario should have a label that describes it.

```xml
<x:scenario label="description">
```

Scenarios can be [nested](https://github.com/xspec/xspec/wiki/Nesting-Scenarios), shared, [focused, or pending](https://github.com/xspec/xspec/wiki/Focusing-Your-Efforts).

When the test file is executed by XSpec, each scenario is evaluated by using the XProc file to run the specified step and then checking the results to find out if they matche the expectations.

## x:call
The `x:call` element is used to define the step to be called.
Input port values are supplied using the `x:input` element and options are supplied using the `x:option` element.

```xml
<x:call step="eg:demo">
   <x:input port="source">
      <p:document href="document.xml"/>
   </x:input>
   <x:input port="id-data">
      <element-with-id xml:id="a123"/>
   </x:input>
   <x:option name="wrapper" select="QName('','outermost')"/>
</x:call>
```

## x:input
The `x:input` element is used to define documents for an input port on the step being called.
It must specify the port name in the `@port` attribute.
The `@as` attribute can be set to define the sequence type of documents in the `x:input` element (it has no effect when using child `p:document` elements).
The documents can be specified in a number of ways:
- with the `@href` attribute
- with the `@select` attribute
- with embedded content
- with child `p:document` elements

XSpec wraps each wrappable item individually in a document node.

To supply multiple documents using `x:input` you can:
- have more than 1 `p:document` child element
- embed multiple nodes as siblings
- use a `@select` that evaluates to a sequence of multiple nodes

**_NOTE:_** these cannot be combined.

**_NOTE:_** the `p:document` method is the only one that gives a meaningful `base-uri` property within the XProc step. 

## x:option
The `x:option` element is used to define a value for an option on the step being called.
The `@as` attribute can be set to define the sequence type of the `x:option` element (it has no effect when using a child `p:document` element).
Values can be specified in a number of ways:
- with the `@href` attribute
- with the `@select` attribute
- with embedded content
- with a child `p:document` element


## p:document
The `p:document` element is the XProc `p:document` element. It is not in the XSpec namespace.
The element is executed by the XProc processor, not by XSpec. The execution by XProc offers the following functionality that the syntaxes not using `p:document` do not offer:
- documents loaded via the `@href` attribute have properties defined by the XProc processor, in particular the `content-type`. The XProc processor generally determines the `content-type` based on the file extension. For example, `stylesheet.xsl` would have a `content-type` of `application/xslt+xml`, but if the same document were passed to the XProc processor using `x:input href="stylesheet.xsl"`, the XProc processor would receive the document data and the `content-type` would be `application/xml`.
- the `@href` value can be an attribute value template (AVT). 
- you can pass additional parameters to the XProc processor using `p:document/@parameters`. For instance, line numbering can be turned on for the document, even if line numbering is turned off by the configuration file. That could be beneficial if validating the document in the XProc step, as line and column numbers are likely to be available if any errors occur.
- XProc variables defined in the XProc pipeline file can be used, but XSpec variables, such as `$x:xspec-uri`, cannot be used.

### Setting `line-numbering`
Line numbering is set using the `@parameters` attribute as a `map{}`. The map value can be specified using a namespace prefix or an expanded QName as shown below:

XML Calabash
```
<p:document href="stylesheet.xsl" parameters="map{'cx:line-numbering':true()}" />
<p:document href="stylesheet.xsl" parameters="map{'Q{http://xmlcalabash.com/ns/extensions}line-numbering':true()}" />
```

MorganaXProc-IIIee
```
<p:document href="stylesheet.xsl" parameters="map{'mox:use-line-numbers':true()}" />
<p:document href="stylesheet.xsl" parameters="map{'Q{http://www.xml-project.com/morganaxproc}use-line-numbers':true()}" />
```

## x:expect
`x:expect` describes what the 'expected' result should be: things that should be true of the results of the step invocation described by the scenario. Each expectation is specified with an `x:expect` element. The label attribute on the `x:expect` element gives a human-readable description of the expectation.

The results of the step invocation are the documents and their properties, produced on all the output ports. 

Parts of the result can be accessed in the following ways:
- a document from a specific output port - use the `@port` attribute
- document properties from a specific port - use the `@port` attribute and the `$x:document-properties` variable to test the document properties (see below)
- the whole output - omit the `@port` attribute and use the `$x:result` variable (see below)

### The raw actual result (`$x:result`)
The `$x:result` value is a map with a key named 'ports', that is itself a map of the outputs:
- the keys are the names of the output ports
- the value of each output port is a map with 2 keys:
  - `document` - the value if the document for the output port
  - `document-properties` - the value is a map of the XProc document properties

An example is below:

```json
map{
   'ports':
     map{
         'output-port1': (
          map{
              'document': document{<svg/>},
              'document-properties': map{QName('', 'content-type'): 'image/svg+xml',...}
             },
         map{
             'document': document{<foo/>},
             'document-properties': map{QName('', 'content-type'): 'application/xml',...}
            }
         ),
       'output-port2': (
        map{
            'document': 0,
            'document-properties': map{QName('', 'content-type'): 'application/json',...}
           }
        )
     }
}
```

### The document properties (`$x:document-properties`)
The `$x:document-properties` value is a map of the document properties for a specific output port.
In the example above, the `$x:document-properties` variable contains the value from the `document-properties` key for the specified output port.
E.g. 
```xml
<x:expect port="output-port2" test="$x:document-properties" ...
```

evaluates the `test` attribute as
 
```json
map{QName('', 'content-type'): 'application/json',...}
```

### Multiple output documents

If the expected result you supply is port-specific and not filtered (that is, `x:expect` has a `@port` but not a `@test` attribute), you can specify multiple expected output documents. Ways to do this:

- embed multiple nodes as siblings
- use a `@select` that evaluates to a sequence of multiple nodes

XSpec wraps each wrappable item individually in a document node.

### Other x:expect features

Other aspects of `x:expect` are described in the following sections:
- [Describing only the expected result](Writing-Scenarios#Describing-only-the-expected-result)
- [Describing the expected result and filtering the actual result](Writing-Scenarios#Describing-the-expected-result-and-filtering-the-actual-result)
- [Describing an `xs:boolean` XPath expression](Writing-Scenarios#describing-an-xsboolean-xpath-expression)
- [Ignoring some portions (...) in the expected result](Writing-Scenarios#ignoring-some-portions--in-the-expected-result)



## x:helper
`x:helper` allows you to integrate your own test helper modules into the test runner. For example, you can write one or more `x:helper` lines like this

```xml
<x:description ...>
  <x:helper xproc="helper.xpl" />
  ...
```

and then the public steps can be used in XSpec. The test helper steps are available within XPath expressions located in your test suite, such as in `x:expect/@select` attributes.

XSLT test helpers can also be used when testing XProc; see [Integrating Your Own Test Helpers](Integrating-Your-Own-Test-Helpers). 

## x:import
Scenarios can be imported from a separate file. This allows more flexibility for organizing your test cases. To import scenarios from another file use the `x:import` element and specify the XSpec file to import using the @href attribute:

```xml
<x:import href="filename.xspec" />
```
