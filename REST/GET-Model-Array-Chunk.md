### Description

Used to retrieve a chunk (hypercube) from an array artifact.  The caller specifies an attribute to return, and a half-open range of coordinates along each dimension in the underlying array.  Out-of-range attributes and coordinates are ignored, in which case the results will still contain in-range data.

Two forms of request are supported: the first returns a single numeric attribute as a contiguous collection of bytes, in little-endian or big-endian format and "C" order (last coordinate varies the fastest).  The second form returns an attribute in JSON format, and is the only way to retrieve string attributes.  Attributes are specified via their zero-based integer index.

### Requests

#### Syntax

The first syntax is used to retrieve one numeric attribute within the given range of coordinates, and must accept application/octet-stream as the result content-type.  The second syntax is used to retrieve one string attribute within the given range of coordinates, and must accept application/json as the result content-type:

    GET /models/(mid)/artifacts/(aid)/array-chunk?attribute=...&ranges=...&byteorder=...
    GET /models/(mid)/artifacts/(aid)/array-chunk?attribute=...&ranges=...

#### Accepts

Query string.

### Responses

#### Returns

application/octet-stream, application/json

### Examples

#### Sample Request

    GET /models/e97077e27af141d6a06f17c9eed6c17a/artifacts/canonical-variables/array-chunk?attribute=0&ranges=0,3,0,3 HTTP/1.1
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
    
    [ [ ["a", "b", "c"], ["d", "e", "f"], ["g", "h", "i"] ] ]

### See Also

* [[GET Model Array Metadata]]
