### Description

Upload a table from the client to the model.

### Requests

#### Syntax

    PUT /models/(mid)/table/(name)

#### Accepts

form/multipart

### Examples

#### Sample Request

    {
      "nan-row-filtering" : true,
      "file" : <form/multipart file object>
    }
