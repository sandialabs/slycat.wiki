### Description

Used to retrieve a chunk (subset of rows and columns) from a 1D arrayset array artifact.  Data is returned as a JSON array-of-arrays containing column-oriented data, one array for each column specified in the request.   Both rows and columns may be specified using arbitrary combinations of half-open ranges and individual indices.  The ordering of results (both rows and columns) always matches the order of rows and columns in the request.  Out-of-range rows or columns are ignored, in which case the results will still contain in-range data.  If the caller specifies a name using the optional "index" query parameter in the request, the response will be adjusted to include an additional index column with the given name and zero-based row indices.  The optional "sort" query parameter can be used to return the results in sorted order.

### Requests

#### Syntax

    GET /models/(mid)/artifacts/(aid)/table-chunk?rows=...&columns=...&index=...&sort=...

#### Accepts

Query string.

### Responses

#### Returns

application/json

### Examples

#### Sample Request

    GET /models/43458f5f643a49d2af0927d006f85610/artifacts/data-table/table-chunk?rows=0-12&columns=0-3 HTTP/1.1
    Host: localhost:8092
    Authorization: Basic c2x5Y2F0OnNseWNhdA==
    Accept-Encoding: gzip, deflate, compress
    Accept: */*
    User-Agent: python-requests/1.2.0 CPython/2.7.3 Linux/2.6.32-358.6.1.el6.x86_64

#### Sample Response

    HTTP/1.1 200 OK
    Date: Tue, 30 Apr 2013 21:47:48 GMT
    Content-Length: 249
    Content-Type: application/json
    Server: CherryPy/3.2.2
    
    {
      "column-names": ["column-0", "column-1", "column-2"],
      "rows": [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11],
      "data": [ [4, 0, 9, 3, 4, 2, 6, 1, 1, 4, 6, 1], [10, 4, 2, 9, 0, 3, 4, 1, 7, 5, 2, 4], [3, 8, 7, 0, 5, 0, 3, 8, 1, 6, 0, 1] ],
      "columns": [0, 1, 2]
    }

#### Complex Request

The following request retrieves rows [0, 10), 15, 16, and 17 and columns [2, 5) and 8:

    GET /models/(mid)/artifacts/(aid)/table-chunk?rows=0-10,15,16,17&columns=2-5,8

### See Also

* [[GET Model Table Metadata]]
* [[GET Model Table Sorted Indices]]
* [[GET Model Table Unsorted Indices]]