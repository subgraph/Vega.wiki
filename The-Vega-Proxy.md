# The Vega Proxy

## 1. Intro

The intercepting proxy is situated between the browser and the web server hosting the application being tested. The proxy can peer inside all requests that come from the browser and all responses that are returned from the server. Vega can also intercept requests and responses, holding those of interest, so that they can be modified before being passed on. HTTPS communications are handled with dynamically generated certificates signed by a Vega generated signing certificate that can be imported into the browser certificate store.

Your browser must be configured to use the proxy. Click here for instructions on configuring various browsers to use the Vega proxy.

## 2. Preferences

Before using the proxy, you may want to configure its preferences. To do that, click on the "Window" menu item and select preferences. Here you can configure the following settings: 

* Default User-Agent

This User-Agent string will be appended to received requests that do not contain a User-Agent string before the request is passed on to its destination.

* Override client User-Agent

Enabling this setting will result in any User-Agent string sent by the client to be overridden by the Default User-Agent.

* Prevent browser caching

Enabling this setting will result in the removal of HTTP headers used by the browser to enable caching.

* Prevent intermediate (proxy) caching

    Enabling this setting will result in the removal of HTTP headers used by intermediate caches, such as proxies and gateways, to enable caching. It will also add headers to instruct any upstream caches not to cache.

* The Listener sub-menu allows you to configure proxy listener addresses and ports.

## 3. Getting Started

To turn the proxy on, click the green arrow in the top left corner. To stop the proxy at any time, click the red square. 

When the proxy is turned on, the indicator "light" at the bottom will be green. 

### 4. Browsing through the proxy 

Once the proxy is turned on and your browser has been configured to use it, you can begin using it to browse the web. As you do so, the request viewer will begin to be populated with requests and responses as they are logged. Responses received through the proxy are also passed through scanner response processing modules. These modules can be configured by clicking on the wrench icon beside the start and stop icons in the top left corner. 

### 5. The request log and filters

The list of requests can get long, so it's possible to filter the list to narrow it down to only those that may be interesting. To do this, click the sieve icon in the top right corner of the request list. Clicking on an item in the web view will dynamically filter the request log to match the selected item. 

Request filter rules can then then be set, for example to list only those requests where the hostname contains "subgraph". Once filter rules have been added to the list, only those requests and responses matching all of the filters will be displayed. 

Clicking the green cycle icon beside the sieve icon clears the request filter.

We will now introduce the message viewer, the framework for visually representing HTTP request and response data. Click on a request to see open it in the message viewer. 

## 6. Message viewer

Both requests and responses are rendered by Vega in a powerful component known as the message viewer. HTML syntax is highlighted.

The message viewer displays requests and responses. The requests can be arranged in different ways, selected with icons seen on the top left side of the image below: with tabs to select between request and response, side by side, or stacked. 

Users can search within a request or response by pressing CTRL-F and opening a search box.

The message viewer supports some limited content analysis capabilities, which will be extended in the future. The message viewer can render images. Binary data, including images, can also be viewed and edited with a built-in hex editor. 

## 7. Request editor and request replaying

Right clicking on a request will produce a button to replay it. Clicking on this button will open a request editor view. 

![Selecting request to replay](https://support.subgraph.com/trac/raw-attachment/wiki/ProxyIntro/Proxy%20-%20Replay%20Request.png)

The request editor is a central part of using the Vega proxy.
 
![Header editor text](https://support.subgraph.com/trac/raw-attachment/wiki/ProxyIntro/Proxy%20Request%20Editor%20-%20Free%20Text.png)

The headers can be edited in the free text box, as shown above, or in a structured table view: 

![Headers table view](https://support.subgraph.com/trac/raw-attachment/wiki/ProxyIntro/Proxy%20Request%20Editor%20-%20Headers%20Table.png)

As an example, we will replay a request and modify the URI of the request line in order to produce a 404 error. To send a request that has been modified, click the green arrow in the top right corner of the request editor view. 

![Proxy request editor send modified request](https://support.subgraph.com/trac/raw-attachment/wiki/ProxyIntro/Proxy%20Request%20Editor%20-%20Response.png)

It worked! The modified request line produced a 404. The response is visible in the box below where the request is displayed. 

. Passthrough Mode

After the browser has been configured to use the proxy, it may be desirable to use the browser without having Vega perform any processing or interception. Passthrough Mode, which is enabled by clicking on the fourth icon in the top left corner, prevents Vega from logging requests, intercepting messages, and passing responses through scanner response processing modules. 