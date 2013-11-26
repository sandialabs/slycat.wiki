### Description

Upload a hypercube (slice) of data to be stored as an array attribute.

### Requests

#### Syntax

    POST /models/(mid)/array-sets/(name)/arrays/(array)/attributes/(attribute)

#### Accepts

multipart/form-data

The request must contain a parameter "byteorder" with the endianness of the data, a parameter "ranges" containing the extents of the uploaded hypercube, and a file parameter "data" containing the array data in "C" (last coordinate varies fastest) order with the given endianness.

#### Precondition

The destination array must have already been created with [[POST Model Arrayset Array]].

### Examples

#### Sample Request

    POST /models/25f1cdb62c34465286cecbaeccc1460d/array-sets/test-array-set/arrays/0/attributes/0 HTTP/1.1
    Host: localhost:8093
    Content-Length: 470
    Accept-Encoding: gzip, deflate, compress
    Accept: */*
    User-Agent: python-requests/1.2.3 CPython/2.7.5 Linux/2.6.32-358.23.2.el6.x86_64
    Content-Type: multipart/form-data; boundary=573af150d64b4d70b35689f41c136ed3
    Authorization: Basic c2x5Y2F0OnNseWNhdA==
    
    --573af150d64b4d70b35689f41c136ed3
    Content-Disposition: form-data; name="byteorder"
    
    little
    --573af150d64b4d70b35689f41c136ed3
    Content-Disposition: form-data; name="ranges"; filename="ranges"
    Content-Type: application/octet-stream
    
    [[0, 5]]
    --573af150d64b4d70b35689f41c136ed3
    Content-Disposition: form-data; name="data"; filename="data"
    Content-Type: application/octet-stream
    
    ........................................
    --573af150d64b4d70b35689f41c136ed3--

#### Sample Response

    HTTP/1.1 200 OK
    Date: Tue, 26 Nov 2013 16:40:05 GMT
    Content-Length: 4
    Content-Type: application/json
    Server: CherryPy/3.2.2
    
    null

### See Also

* [[POST Model Arrayset]]
* [[POST Model Arrayset Array]]