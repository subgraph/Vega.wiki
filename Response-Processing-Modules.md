[[Home]] > [[API]] > [[Response-Processing-Modules]]

# Response Processing Modules

## 1. Intro

When enabled for either the scanner or the proxy, response processing modules are run on every HTTP response received. They are written in Javascript.

They are located in the directory:

    scripts/scanner/modules/response

Response processing modules can do things like execute regular expressions on response body content or header fields. They can also store information in the internal knowledge base and generate alerts.

## 2. Module object

Every response processing module must declare two things: a module object, and a _run()_ function. The module object must set the value of the _type_ property to "response-processor".

    var module = {
      name : "E-Mail Finder Module",
      type: "response-processor",
       defaultDisabled: true
    };

If set to true, the property _defaultDisabled_ will cause the module to be unselected by default. This is useful for modules that are unstable or expensive to run.

## 3. _run(request, response, ctx)_ function

The _run()_ function is the entry point for the module. Vega invokes it, passing three parameters:

* request:
  [Request Object](https://github.com/subgraph/Vega/wiki/Request-JS-Object) representing the original HTTP request.
* response:
  [Response Object](https://github.com/subgraph/Vega/wiki/Response-JS-Object) representing the original HTTP response. 
* ctx:
  [Response Processing Module Context Object](https://github.com/subgraph/Vega/wiki/Response-Processing-Modules) storing information about the module context. The context object also exposes the Vega [[API]].

## 4. Request Object

The request parameter is a _org.apache.http._[[HttpRequest|Request-Object]] object storing the original request for which the response is being processed. The module can access properties of this object such as the request line (which contains the URI) and headers.

### 4.1 Useful Properties of the Request Object

A detailed description of the [[Request Object|Request-Object]] can be found on its Wiki page.

_request.requestLine.method_:

  The HTTP method (String).

_request.requestLine.uri_:

  The URI (String).

_request.headers_:

  An array of HTTP [[Header objects|Header-Object]] sent with the request. The elements of the array are objects with String _name_ and _value_ properties.

## 5. Response Object

A detailed description of the [[Response Object|Response-Object]] can be found on its Wiki page.

## 6. Context Object ( _ctx_ ) 

The context object stores information about the module's environment (scan environment or proxy) and exposes the Vega [[API]] for generating alerts and accessing the knowledgebase. The context for a response processing module is different than the context for basic modules.

### 6.1 Generating Alerts

    context.alert(type, request, response, properties)

This method is used to generate an alert. 

Example: 

    ctx.alert("vdirlist", request, response, {
              output:   response.bodyAsString,
              key:      "vdirlist:" + key,
              resource: request.requestLine.uri
    });



The _type_ parameter corresponds to the filename, without its extension, of the XML alert that is to be used to render the alert.

The request and response parameters are the same objects as were passed to the _run()_ function. 

The final parameter is a properties object, which is defined in this example anonymously. The properties object has as properties the following key/value pairs:

_output_:

   A segment of data to be used in the "output" section of the alert. For example: matched content from the response body.

_resource_:
 
  The affected resource, to be included in the alert. This is often the URI, but it could be part of the URI.

_key_:
 
   A unique string that can be used to prevent the generation of multiple alerts for the same issue. The scheme for generating such a string will depend on the characteristics of the module and is up to the module writer to design. In the below example, we generate the key from the web path. This is relatively simple, and more complex schemes to prevent duplicate alerts may be necessary (e.g. incorporating detected data from the response.):

    var key = request.requestLine.uri;
    var index = sub.indexOf('?');

    if (index >= 0) {
      key = key.substring(0, index);
    }

### 6.2 Storing and Retrieving Properties

Vega has an internal knowledge base where arbitrary information can be shared between modules using key/value pairs. There are several methods to store and retrieve different types of data.

Storing and retrieving Objects:
 
    void context.setProperty(String name, Object value)

    Object context.getProperty(String name, Object value)

Storing and retrieving Strings:

    void context.setStringProperty(String name, String value)

    String context.getStringProperty(String name, String value)

Storing and retrieving Integers:

    void context.setIntegerProperty(String name, Integer value)

    Integer context.getIntegerProperty(String name, Integer value)

A module can obtain a List of all keys in the knowledge base with this method:

    List<String> context.propertyKeys()

[[Home]] > [[API]] > [[Response-Processing-Modules]]

Have feedback on Vega? Our documentation? Please [[tell us|Contact]].