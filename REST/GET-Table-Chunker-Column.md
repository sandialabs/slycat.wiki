### Description

Used to retrieve a column (subset of rows) from a table chunker.  Data is returned as either a JSON array (for string columns) or a collection of binary bytes (for all other column types).  Bytes are returned in little-endian order by default, but may be returned in big-endian order if requested by the client.  The rows to return may be specified using arbitrary combinations of half-open ranges and individual indices.  The ordering of results always matches the order of rows.  Out-of-range rows are ignored, in which case the results will still contain in-range data.

### Requests

#### Syntax

    GET /workers/(wid)/table-chunker/column?rows=...&column=...&byteorder=

#### Accepts

Query string.

### Responses

#### Returns

application/octet-stream

### Examples

#### Sample Request

The following request retrieves rows [0, 12) from column 0 in little-endian order:

    GET /workers/43458f5f643a49d2af0927d006f85610/table-chunker/chunk?rows=0-12&column=0&byteorder=little HTTP/1.1
    Host: localhost:8092
    Authorization: Basic c2x5Y2F0OnNseWNhdA==
    Accept-Encoding: gzip, deflate, compress
    Accept: */*
    User-Agent: python-requests/1.2.0 CPython/2.7.3 Linux/2.6.32-358.6.1.el6.x86_64

#### Sample Response

    HTTP/1.1 200 OK
    Date: Tue, 30 Apr 2013 21:47:48 GMT
    Content-Length: 249
    Content-Type: application/octet-stream
    Server: CherryPy/3.2.2
    
    (binary bytes in little-endian order)

#### Complex Request

The following request retrieves rows [0, 10), 15, 16, and 17 from column 5 in big-endian order:

    GET /workers/(wid)/table-chunker/column?rows=0-10,15,16,17&column=5&byteorder=big

### See Also

* [[GET Table Chunker Chunk]]
* [[GET Table Chunker Metadata]]
* [[GET Table Chunker Search ]]
* [[PUT Table Chunker Sort]]