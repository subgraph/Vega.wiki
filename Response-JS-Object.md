# Response Objects

Response objects store information about a HTTP response.

## Properties

    response.allHeaders

Returns an array of [Header](https://github.com/subgraph/Vega/wiki/Header-JS-Object) objects

    response.fetchFailed

Returns a boolean value indicating if the scanner failed to retrieve the request

    response.document

Returns an [HtmlDocument HTMLDocument] object if the response content is HTML, _null_ otherwise.

    response.code

Returns the HTTP response status code as an integer.

    response.originalRequest

Returns the [Request object](https://github.com/subgraph/Vega/wiki/Request-JS-Object) which was sent.

    response.rawResponse

Returns the [HttpResponse](http://hc.apache.org/httpcomponents-core-ga/httpcore/apidocs/org/apache/http/HttpResponse) object.

    response.host

Returns the [HttpHost](https://github.com/subgraph/Vega/wiki/HttpHost-JS-Object) describing the host the request was sent to.

    response.bodyAsString

Returns the body of the response as a String, or _null_ if no response body is available.

    response.mostlyAscii

Returns true if the response body appears to be text rather than binary.

    response.fingerprint
  
Returns the IPageFingerPrint of the response body.

    response.milliseconds

Returns the time in milliseconds between sending the request and receiving the response.

## Functions

    response.hasHeader(name)

Returns true if a HTTP header exists with the specified name.

    response.getFirstHeader(name)

Returns the first [Header](https://github.com/subgraph/Vega/wiki/Header-JS-Object) with the specified name, or null if no such header exists.

    response.getHeaders(name)

Returns an array of [Header](https://github.com/subgraph/Vega/wiki/Header-JS-Object) objects for the given name.  If no such headers exist, returns an empty array.