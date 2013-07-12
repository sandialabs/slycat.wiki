### Description

Returns information about all running workers.  The results will contain an array of worker status information, and a revision number.  Clients may choose to perform naive polling by making repeated requests without the revision number.  Alternatively, clients may use the revision number in subsequent requests to perform long-polling - if nothing has changed since revision number was issued, the request will block until a worker's status changes or a timeout expires.

### Requests

#### Syntax

The first version of this request always returns immediately with the current workers:

    GET /workers

The second version of this request doesn't return until there are more recent changes to worker state:

    GET /workers?revision=xxx

... in this case, the client should make the request using the revision number returned by the previous request.  This allows the server to determine whether there is new data to return to the client or not.

### Responses

#### Returns

application/json

### Examples

#### Sample Request

The following is a basic request without an accompanying revision:

    GET /workers HTTP/1.1
    Host: localhost:8092
    User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:17.0) Gecko/20130402 Firefox/17.0
    Accept: application/json, text/javascript, */*; q=0.01
    Accept-Language: en-US,en;q=0.5
    Accept-Encoding: gzip, deflate
    Connection: keep-alive
    X-Requested-With: XMLHttpRequest
    Referer: http://localhost:8092/models/e3b348fc6bc947bc88b6605657b3f7c4
    Authorization: Basic c2x5Y2F0OnNseWNhdA==

#### Sample Response

The following response would be typical, either returned immediately because the client didn't provide a revision or returned when the revision has changed:

    HTTP/1.1 200 OK
    Date: Wed, 24 Apr 2013 19:51:10 GMT
    Content-Length: 210
    Content-Type: application/json
    Server: CherryPy/3.2.2
    
    {
      "revision": 65, 
      "workers": [
        {
          "_id": "1ea9180883db400d8ee81a7fe2152190", 
          "creator": "slycat", 
          "finished": "2013-04-25T18:01:42.455714", 
          "message": "Complete.", 
          "name": "30-second countdown", 
          "progress": 1.0, 
          "result": "succeeded", 
          "started": "2013-04-25T18:01:12.413723", 
          "uri": "/"
        }
      ]
    }

#### Timeout Response

The following response would be returned by the server when the current revision hasn't changed, but the request has timed-out:

    HTTP/1.1 204 No Change.
    Date: Wed, 24 Apr 2013 19:51:10 GMT
    Content-Length: 210
    Content-Type: application/json
    Server: CherryPy/3.2.2
    
