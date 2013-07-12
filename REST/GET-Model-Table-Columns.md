### GET /workers/(wid)/model/table-columns?name=...

Accepts: query string

Returns: application/json

Description: Returns information about an existing table artifact.

Preconditions: the table artifact already exists.

Sample request:

    GET /workers/(wid)/model/table-columns?name=MyTable

Sample response:

    {
      "column-names" : ["Name", "Height", "Weight"],
      "column-types" : ["string", "double", "double"]
    }

