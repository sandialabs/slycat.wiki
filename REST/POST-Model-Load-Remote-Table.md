### POST /workers/(wid)/model/load-remote-table

Accepts: application/json

Returns: application/json

Description: Loads a table from a remote host into the model.

Precondition: A connection to the remote host must already exist.  The table name cannot already be in-use.

Sample request:

    {
      "name" : "MyTable",
      "nan-row-filtering" : true,
      "path" : "/path/to/resource",
    }

