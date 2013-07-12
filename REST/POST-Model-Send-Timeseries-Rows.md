### Description

Send a collection of rows to be appended to a timeseries.

### Requests

#### Syntax

    POST /workers/(wid)/model/send-timeseries-rows

#### Accepts

form/multipart

#### Preconditions

The timeseries must already exist.

### Responses

#### Returns

application/json

### Examples

#### Sample Request

    POST /workers/05b0148c74d4486eb65dfbb0757d4e45/model/send-timeseries-rows HTTP/1.1
    Host: localhost:8092
    Content-Length: 3877
    Accept-Encoding: gzip, deflate, compress
    Accept: */*
    User-Agent: python-requests/1.2.0 CPython/2.7.3 Linux/2.6.32-358.2.1.el6.x86_64
    Content-Type: multipart/form-data; boundary=4148a8c107174d1fbb025bdad03e6372
    Authorization: Basic c2x5Y2F0OnNseWNhdA==
    
    --4148a8c107174d1fbb025bdad03e6372
    Content-Disposition: form-data; name="name"
    
    timeseries-0
    --4148a8c107174d1fbb025bdad03e6372
    Content-Disposition: form-data; name="rows"; filename="rows"
    Content-Type: application/octet-stream
    
    ............................-..?..!.0..?..dj.F.?....-..?.....;.?...>.Z.?.N.\b1.?`....1.?.3...Q.?....-..?
    ]...1.?.^.....?..&D...?...$.N.?ht.
    ...
    .............@........F........-DT.!.@-...X:.......(..
    --4148a8c107174d1fbb025bdad03e6372--

#### Sample Response

    HTTP/1.1 200 OK
    Date: Thu, 11 Apr 2013 22:13:30 GMT
    Content-Length: 4
    Content-Type: application/json
    Server: CherryPy/3.2.2
    
    null

### See Also

* [[POST Model Start Timeseries]]
* [[POST Model Finish Timeseries]]
