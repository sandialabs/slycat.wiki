### Description

Begins incremental upload of a table.

Callers must must start a table before using [[POST Model Send Table Rows]] to upload data into the table.

Note that callers are free to start multiple tables / other data structures simultaneously, i.e. you don't have to finish one table before starting another.

### Requests

#### Syntax

    POST /workers/(wid)/model/start-table

#### Accepts

application/json

#### Preconditions

The  table name cannot already be in-use.

### Responses

#### Returns

application/json

### Examples

#### Sample Request

    POST /workers/064435dca8644e269aa7c60a59621715/model/start-table HTTP/1.1
    Host: localhost:8092
    Content-Length: 202
    Accept-Encoding: gzip, deflate, compress
    Accept: */*
    User-Agent: python-requests/1.2.0 CPython/2.7.3 Linux/2.6.32-358.2.1.el6.x86_64
    content-type: application/json
    Authorization: Basic c2x5Y2F0OnNseWNhdA==

    {"column-names": ["a0", "a1", "a2", "a3", "a4", "a5", "a6", "a7", "a8"], "column-types": ["double", "double", "double", "double", "double", "double", "double", "double", "double"], "name": "data-table"}

#### Sample Response

    HTTP/1.1 200 OK
    Date: Thu, 11 Apr 2013 21:30:16 GMT
    Content-Length: 4
    Content-Type: application/json
    Server: CherryPy/3.2.2
    
    null

### See Also

* [[POST Model Send Table Rows]]
* [[POST Model Finish Table]]
