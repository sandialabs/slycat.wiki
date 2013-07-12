### POST /workers/(wid)/model/load-table

Accepts: form/multipart

Returns: application/json

Description: Loads a table from the client into the model.

Precondition: The table name cannot already be in-use.

Sample request:

    {
      "name" : "MyTable",
      "nan-row-filtering" : true,
      "file" : <form/multipart file object>
    }

