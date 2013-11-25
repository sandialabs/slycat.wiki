### Description

Send a collection of rows to be appended to a table.  Clients should post model rows repeatedly until all rows have been uploaded.

Clients **must** post rows in-order, and must take care to ensure that each post is completed before beginning the next, i.e. uploads for a specific table are serial.

Note that nothing prevents clients from uploading in parallel across _multiple_ tables.

### Requests

#### Syntax

    POST /workers/(wid)/model/send-table-rows

#### Accepts

multipart/form-data

The request must contain a parameter "name" with the table name, and a file parameter "rows" containing the dense row information, stored in SciDB binary format.

#### Precondition

The table must already have been started with [[POST Model Start Table]].

### Responses

#### Returns

application/json

### Examples

#### Sample Request

    POST /workers/064435dca8644e269aa7c60a59621715/model/send-table-rows HTTP/1.1
    Host: localhost:8092
    Content-Length: 995
    Accept-Encoding: gzip, deflate, compress
    Accept: */*
    User-Agent: python-requests/1.2.0 CPython/2.7.3 Linux/2.6.32-358.2.1.el6.x86_64
    Content-Type: multipart/form-data; boundary=e7cfe954b70b4d9586af2c3e8ca2951b
    Authorization: Basic c2x5Y2F0OnNseWNhdA==
    
    --e7cfe954b70b4d9586af2c3e8ca2951b
    Content-Disposition: form-data; name="name"
    
    data-table
    --e7cfe954b70b4d9586af2c3e8ca2951b
    Content-Disposition: form-data; name="rows"; filename="rows"
    Content-Type: application/octet-stream
    
    ...?j..?D..A.?.?.......?j......?1.~
    ...?U..\...?T.3....?vx.....?..p....?....G..?.n.X...?...J.-.?.%..R..?.......?6.9v...?].R..K.?6..it^.?.63C\.~?..\.d..?..3,n(.?..9k(..?..T..Y.?..E....?&......?3?6.BJ.?4
    ~..~.?...F...?..c.kN.?D......?`..e`~.?.......?.O.+n..?....-..?..%+...?
    .;..j.?...7...?1z?....?.5i..M.?.:.\./.?...e...?....q..?..u.^f.?*^+A.l.?....QP.?.@...o.?*...M..?....p..?.4.0...?..1....?.r.....?4<.w69.?..R*...?$..Oz..?.[t....?.K.=.V.?...sk&.?c..%.'.?....k
    .?...a...?d
    .....?.......?iWD....?I..e...?!...`..?...ZiZ.?f..3.$.?"k.....?J"'....?..V....?..E..h.?N?.H-K.?U.^1.x.?..T./ .?.~`n...?X...R[.?.9.NM..?..q....?fF.(...?...1}..?.......?.}d....?DoxAi..?..p....?..B ...?...>...?]..@.F.?.....e.?0{.....?mS.o...?H.3....?
    --e7cfe954b70b4d9586af2c3e8ca2951b--

#### Sample Response

    HTTP/1.1 200 OK
    Date: Thu, 11 Apr 2013 21:30:16 GMT
    Content-Length: 4
    Content-Type: application/json
    Server: CherryPy/3.2.2
    
    null

### See Also

* [[POST Model Start Table]]
* [[POST Model Finish Table]]