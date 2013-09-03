### Description

Used to retrieve a chunk (hypercube) from an array chunker.  The caller specifies an attribute or a collection of attributes to return, along with a half-open range of coordinates along each dimension in the underlying array.  Out-of-range attributes and coordinates are ignored, in which case the results will still contain in-range data.

Two forms of request are supported: the first returns a single numeric attribute as a collection of bytes, in little-endian or big-endian format and "C" order (last coordinate varies the fastest).  The second form returns one-or-more string-or-numeric attributes in JSON format.

### Requests

#### Syntax

The first syntax is used to retrieve one numeric attribute within the given range of coordinates, and must accept application/octet-stream as the result content-type.  The second syntax is used to retrieve one-or-more attributes within the given range of coordinates, and must accept application/json as the result content-type:

    GET /workers/(wid)/array-chunker/chunk?attribute=...&ranges=...&byteorder=...
    GET /workers/(wid)/array-chunker/chunk?attributes=...&ranges=...

#### Accepts

Query string.

### Responses

#### Returns

application/octet-stream, application/json

### Examples

#### Sample Request

    GET /workers/e97077e27af141d6a06f17c9eed6c17a/array-chunker/chunk?attributes=0&ranges=0,3,0,3 HTTP/1.1
    Host: localhost:8092
    Authorization: Basic c2x5Y2F0OnNseWNhdA==
    Accept-Encoding: gzip, deflate, compress
    Accept: application/json
    User-Agent: python-requests/1.2.0 CPython/2.7.3 Linux/2.6.32-358.6.2.el6.x86_64

#### Sample Response

    HTTP/1.1 200 OK
    Date: Tue, 11 Jun 2013 19:00:50 GMT
    Content-Length: 255
    Content-Type: application/json
    Server: CherryPy/3.2.2
    
    {
      "ranges": [ [0, 3], [0, 3] ],
      "attributes": [0],
      "data": [ [ [-0.0744476386056288, -0.02612342926136478, 0.9969507795315047], [-0.006206826638052064, 0.998799278906663, -0.025408145897209362], [0.9972056078909358, 0.04144353869008682, -0.0737805483416324] ] ]
    }

### See Also

* [[GET Array Chunker Metadata]]
