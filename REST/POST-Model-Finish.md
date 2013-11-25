### Description

Finalize creation of a model.

### Requests

#### Syntax

    POST /models/(mid)/finish

#### Accepts

### Responses

#### Returns

### Examples

#### Sample Request

    POST /models/e32ef475e084432481655fe41348726b/finish HTTP/1.1
    Host: localhost:8093
    Content-Length: 0
    Authorization: Basic c2x5Y2F0OnNseWNhdA==
    Accept-Encoding: gzip, deflate, compress
    Accept: */*
    User-Agent: python-requests/1.2.3 CPython/2.7.5 Linux/2.6.32-358.23.2.el6.x86_64

#### Sample Response

    HTTP/1.1 202 Finishing model.
    Date: Mon, 25 Nov 2013 20:36:01 GMT
    Content-Length: 0
    Content-Type: text/html;charset=utf-8
    Server: CherryPy/3.2.2

### See Also

* [[POST Project Models]]
* [[GET Model]]
* [[PUT Model]]
* [[DELETE Model]]
