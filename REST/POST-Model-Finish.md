### Description

Finalize creation of a model.

### Requests

#### Syntax

    POST /workers/(wid)/model/finish-table

#### Accepts

application/json

#### Preconditions

The table must have been created with [[POST Model Start Table]].

### Responses

#### Returns

application/json

### Examples

#### Sample Request

    POST /workers/064435dca8644e269aa7c60a59621715/model/finish-table HTTP/1.1
    Host: localhost:8092
    Content-Length: 22
    Accept-Encoding: gzip, deflate, compress
    Accept: */*
    User-Agent: python-requests/1.2.0 CPython/2.7.3 Linux/2.6.32-358.2.1.el6.x86_64
    content-type: application/json
    Authorization: Basic c2x5Y2F0OnNseWNhdA==
    
    {"name": "data-table"}

#### Sample Response

    HTTP/1.1 200 OK
    Date: Thu, 11 Apr 2013 21:30:16 GMT
    Content-Length: 4
    Content-Type: application/json
    Server: CherryPy/3.2.2
    
    null

### See Also

* [[POST Model Start Table]]
* [[POST Model Send Table Rows]]
