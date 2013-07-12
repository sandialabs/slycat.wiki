### GET /workers/(wid)/model/browse?path=...

Accepts: query string

Returns: application/json

Description: retrieves remote filesystem information.

Preconditions: a remote connection already exists.

Sample request:

    GET /workers/(wid)/model/browse?path=/file/of/interest

Sample response:

    {
      "path" : "/file/of/interest",
      "names" : ["a.txt", "b.png", "c.csv", "subdir"],
      "sizes" : [1264, 456730, 78005],
      "types' : ["f", "f", "f", "d"]
    }

