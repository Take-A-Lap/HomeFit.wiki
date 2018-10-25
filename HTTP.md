* HTTP requests and responses

`HTTP or hyper-text transfer protocol is an agreed upon format for transmitting data between devices predominantly used 
 throughout the world wide web. This protocol determines how web servers and browsers should take in response to various 
 commands.`
* HTTP headers

`An HTTP header is a component of the network packet sent by http requests from the client to the server to request specific resources from a web server. These headers are usually in the form of plain text. Types of HTTP requests include. Some information within a HTTP request header includes source IP address and port number, requested URI (data or web page), host (Destination website or web server), type of data the browser will accept in return (text, html, xml, json),  and user’s browser type (Mozilla, Chrome, IE) so that the Web server can send compatible data.`
* HTTP response codes

`In response to HTTP requests, a web server would send back a response (status) code that are messages to give the requesting client feedback on the result of the response. These are usually grouped into the 5 following categories informational responses (100s), successful responses (200s), redirects(300s), client errors(400s), and servers errors(500s).` 
* HTTP basic auth

`The basic HTTP authorization scheme transmits credentials such as a userId / password pair encoded using base64. This is used in cycle where a client requests a resource and the server responds with a Unauthorized 401 error the user is then prompted to send an id/ password back to the server in order to receive access and continue. A base64 encoding is reversible so if your intention is to have this data be secure basic auth should be used in combination with HTTPS.`
* What is a cookie?

`A cookie is a piece of data that a server sends back to a users browser. If the set-cookie header is sent in the response, A browser can then choose to store it and send it back with any future requests to the same server. It can be used to remember if a user is logged in to a website for example. This allows for remembering stateful information of a stateless http request.`  
* AJAX / JSONP

`AJAX or asynchronous Javascript and XML (extensible markup language) is a way of sending asychronous http request data to a web server through a XMLHttpRequest (XHR). JSONP (JSON with Padding) is a way of making a http request to get data from a resource inserting the request in a script tag, and if the server supports JSONP, getting the data by passing a callback param. It is limited to just getting data.`  
* ReST (and how it compares to SOAP, Graph, etc.)

`ReST (Representational State Transfer) is an architecture for the creation of a web service. The uniform architecture allows for interaction message transfer of multiple types, whereas Soap is a specification that transfers data strictly in XML format. GraphQL is a specification that works over a single endpoint and allows for the fetching of specific data, whereas REST uses mulitple endpoints and sends back all the data from the resource.` 
* Asynchronous ReST

`Restfully handling asynchronous data, starts with the requested operation using a separate thread. The server immediately returns a response code of 202-Accepted to notify the client that the data is being processed but not ready yet. In the response body to the client, return a URI that represents the status of the requested operation. Your client should then call the main service method, and when the response is completed, if the response code is 202, note the URI returned in the body. In a background thread, poll the URI, until it returns an indication that the operation is complete.`