### Description

Used to retrieve metadata from a table artifact - for providing interactive, incremental access to extremely large tables.  The metadata for the table describes the number of rows and columns in the table, the name and datatype of each column, and the minimum and maximum values in each column.  If the caller specifies a name using the optional "generate_index" query parameter in the request, the response will be adjusted to include an additional index column with the given name and zero-based row indices.

### Requests

#### Syntax

    GET /models/(mid)/artifact/(aid)/table-metadata?generate_index=...

### Responses

#### Returns

application/json

### Examples

#### Sample Request

    GET /models/43458f5f643a49d2af0927d006f85610/artifacts/data-table/table-metadata?generate_index=Index HTTP/1.1
    Host: localhost:8092
    Authorization: Basic c2x5Y2F0OnNseWNhdA==
    Accept-Encoding: gzip, deflate, compress
    Accept: */*
    User-Agent: python-requests/1.2.0 CPython/2.7.3 Linux/2.6.32-358.6.1.el6.x86_64

#### Sample Response

    HTTP/1.1 200 OK
    Date: Tue, 30 Apr 2013 21:47:48 GMT
    Content-Length: 421
    Content-Type: application/json
    Server: CherryPy/3.2.2
    
    {
      "column-types": ["double", "double", "double", "double", "double", "double", "double", "double", "double", "double", "int64"],
      "column-min": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
      "column-names": ["column-0", "column-1", "column-2", "column-3", "column-4", "column-5", "column-6", "column-7", "column-8", "column-9", "Index"],
      "row-count": 100,
      "column-count": 11,
      "column-max": [10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 99]
    }

### See Also

* [[GET Model Table Chunk]]
* [[GET Model Table Row Indices]]