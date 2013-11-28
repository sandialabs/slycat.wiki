### Description

Upload a table, either from the client to the model or a remote host to the model over SSH.

### Requests

#### Syntax

    PUT /models/(mid)/table/(name)

#### Accepts

form/multipart

To upload a file from the client, specify a single parameter "file" with the file contents.

To upload a remote file, specify parameters "username", "hostname", "password", and "path".

