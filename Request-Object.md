# Request Objects (Javascript API)

The request object passed to a the _run()_ function of a [response processing module](https://github.com/subgraph/Vega/wiki/Response-Processing-Modules) or the callback function of [BasicModules basic] module is a [org.apache.http.HttpUriRequest] (http://hc.apache.org/httpcomponents-client-ga/httpclient/apidocs/org/apache/http/client/methods/HttpUriRequest.html) object, which extends the [HttpRequest](http://hc.apache.org/httpcomponents-core-ga/httpcore/apidocs/org/apache/http/HttpRequest.html) object.

## Properties

    RequestLine request.requestLine

Returns a RequestLine object, which stores information about the request line associated with the request.

    Header[] request.allHeaders

Returns an array of [Header](https://github.com/subgraph/Vega/wiki/Header-API-Object) objects.

## Functions

    Header[] request.headers(String name)

Returns an array of Header objects corresponding to the name _name_.

    Header firstHeader(String name)

Returns the first Header object that matches _name_.

    Header lastHeader(String name)

Returns the last Header object that matches _name_.

    boolean request.containsHeader(String name)

Returns true if the request contains the header _name_.
