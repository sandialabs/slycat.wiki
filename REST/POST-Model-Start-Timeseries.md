### Description

Start incremental creation of a timeseries.

### Requests

#### Syntax

    POST /workers/(wid)/model/start-timeseries

#### Accepts

application/json

#### Preconditions

The timeseries name cannot already be in-use.

### Responses

#### Returns

application/json

### Examples

#### Sample Request

    POST /workers/05b0148c74d4486eb65dfbb0757d4e45/model/start-timeseries HTTP/1.1
    Host: localhost:8092
    Content-Length: 92
    Accept-Encoding: gzip, deflate, compress
    Accept: */*
    User-Agent: python-requests/1.2.0 CPython/2.7.3 Linux/2.6.32-358.2.1.el6.x86_64
    content-type: application/json
    Authorization: Basic c2x5Y2F0OnNseWNhdA==
    
    {"column-names": ["b0", "b1"], "column-types": ["double", "double"], "name": "timeseries-0"}

#### Sample Response

    HTTP/1.1 200 OK
    Date: Thu, 11 Apr 2013 22:13:30 GMT
    Content-Length: 4
    Content-Type: application/json
    Server: CherryPy/3.2.2
    
    null

### See Also

* [[POST Model Send Timeseries Rows]]
* [[POST Model Finish Timeseries]]
