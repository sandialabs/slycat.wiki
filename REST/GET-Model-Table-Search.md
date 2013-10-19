### Description

Used to retrieve rows from a table artifact that contain the specified values.  The query string is a comma-separated list of one-to-many column:value pairs.  The results will contain an array-of-arrays, one array containing matching rows for each column:value pair.  Note that searching across multiple columns is *not* performing a logical operation - each set of results is independent and may be completely disjoint.  It is left to the client to combine results in whatever fashion makes the most sense.

### Requests

#### Syntax

    GET /models/(mid)/artifact/(aid)/table-search?index=...&query=...

#### Accepts

Query string.

### Responses

#### Returns

application/json

### Examples

#### Sample Request

The following request retrieves rows that contain the value "5" in column 1

    GET /models/43458f5f643a49d2af0927d006f85610/artifacts/data-table/table-search?query=1:5 HTTP/1.1
    Host: localhost:8092
    Authorization: Basic c2x5Y2F0OnNseWNhdA==
    Accept-Encoding: gzip, deflate, compress
    Accept: */*
    User-Agent: python-requests/1.2.0 CPython/2.7.3 Linux/2.6.32-358.6.1.el6.x86_64


#### Sample Response

The response will contain a set of "search" specifications that echo the requested search, and a set of corresponding "matches" containing row numbers that matched each search specification.  

    HTTP/1.1 200 OK
    Date: Tue, 30 Apr 2013 21:47:49 GMT
    Content-Length: 72
    Content-Type: application/json
    Server: CherryPy/3.2.2
    
    {
      "matches": [ [6, 17, 27, 28, 44, 52, 53, 54, 87] ],
      "search": [ [1, 5.0] ]
    }

### See Also

* [[GET Model Table Metadata]]
* [[GET Model Table Chunk]]
* [[GET Model Table Column]]