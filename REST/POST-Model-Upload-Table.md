### Description

Upload a table from the client into the model.

### Requests

#### Syntax

    POST /models/(mid)/upload-table/(name)

#### Accepts

form/multipart

### Examples

#### Sample Request

    {
      "nan-row-filtering" : true,
      "file" : <form/multipart file object>
    }

