### POST /browse/users/(username)/hosts/(hostname)

Accepts: application/json

Returns: application/json

Description: retrieves remote filesystem information.

Sample request:

    POST /browse/users/fred/hosts/workstation

    {
       password: "foo",
       path: "/home/fred"
    }

Sample response:

    {
      "path" : "/home/fred",
      "names" : ["a.txt", "b.png", "c.csv", "subdir"],
      "sizes" : [1264, 456730, 78005],
      "types' : ["f", "f", "f", "d"]
    }

