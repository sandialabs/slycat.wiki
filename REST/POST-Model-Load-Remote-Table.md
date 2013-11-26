### Description

Loads a table from a remote host into the model.

### Requests

#### Syntax

    POST /models/(mid)/load-remote-table/(name)/users/(username)/hosts/(hostname)

#### Accepts

application/json

### Examples

#### Sample Request

    {
      "password" : "slycat",
      "nan-row-filtering" : true,
      "path" : "/path/to/resource",
    }

### See Also

* [[POST Browse]]