### Description

Finalize creation of a model.

### Requests

#### Syntax

    POST /workers/(wid)/model/finish-model

#### Accepts

application/json

#### Precondition

All required input artifacts have been loaded / created / stored.

### Responses

#### Returns

application/json

### Examples

#### Sample Request

    POST /workers/064435dca8644e269aa7c60a59621715/model/finish-model HTTP/1.1
    Host: localhost:8092
    Content-Length: 2
    Accept-Encoding: gzip, deflate, compress
    Accept: */*
    User-Agent: python-requests/1.2.0 CPython/2.7.3 Linux/2.6.32-358.2.1.el6.x86_64
    content-type: application/json
    Authorization: Basic c2x5Y2F0OnNseWNhdA==
    
    {}

#### Sample Response

    HTTP/1.1 200 OK
    Date: Thu, 11 Apr 2013 21:30:16 GMT
    Content-Length: 43
    Content-Type: application/json
    Server: CherryPy/3.2.2
    
    {"mid": "7f4b92c00af7465eb594a2ca77d0df91"}

### See Also

* [[POST Project Models]]
