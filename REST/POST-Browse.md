### Description

Retrieves remote filesystem information.

### Requests

#### Syntax

    POST /browse/users/(username)/hosts/(hostname)

#### Accepts

application/json

### Responses

#### Returns

application/json

### Examples

#### Sample Request

    POST /browse/users/fred/hosts/workstation

    {
       password: "foo",
       path: "/home/fred"
    }

#### Sample Response

    {
      "path" : "/home/fred",
      "names" : ["a.txt", "b.png", "c.csv", "subdir"],
      "sizes" : [1264, 456730, 78005],
      "types' : ["f", "f", "f", "d"]
    }

