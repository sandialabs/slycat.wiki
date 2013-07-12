### Description

Sorts the contents of a table chunker - a worker that is responsible for providing interactive, incremental access to extremely large tables.  Subsequent calls to the chunker will return data in the newly-sorted order.

### Requests

#### Syntax

    PUT /workers/(wid)/table-chunker/sort

#### Accepts

application/json

### Responses

#### Returns

application/json

### Examples

#### Sample Request

The following sorts column 0 in ascending order and column 2 in descending order:

    PUT /workers/43458f5f643a49d2af0927d006f85610/table-chunker/sort HTTP/1.1
    Host: localhost:8092
    Content-Length: 47
    Accept-Encoding: gzip, deflate, compress
    Accept: */*
    User-Agent: python-requests/1.2.0 CPython/2.7.3 Linux/2.6.32-358.6.1.el6.x86_64
    content-type: application/json
    Authorization: Basic c2x5Y2F0OnNseWNhdA==
    
    {
      "order": [ [0, "ascending"], [2, "descending"] ]
    }

#### Sample Response

The response indicates the sorting that was performed (note that this might differ from the request, if the request contains any out-of-range colums).

    HTTP/1.1 200 OK
    Date: Tue, 30 Apr 2013 21:47:48 GMT
    Content-Length: 46
    Content-Type: application/json
    Server: CherryPy/3.2.2
    
    {"sort": [ [0, "ascending"], [2, "decending"] ]}

### See Also

* [[GET Table Chunker Metadata]]
* [[GET Table Chunker Chunk]]
* [[GET Table Chunker Search]]