### GET /projects

Returns: text/html, application/json

Description: returns the list of available projects.  The HTML representation provides the main Slycat user interface.

Sample response:

    [
      {
        "_id": "86367006ab314c37b2454a6d21fb6cea",
        "acl": "{\"administrators\": [{\"user\": \"slycat\"}], \"writers\": [], \"readers\": []}",
        "created": "2013-02-11T15:56:57.049425",
        "creator": "slycat",
        "description": "",
        "name": "Timeseries Model Test"
      },
      {
        "_id": "04d0c37c3b16433f8a468fb7bc922c39",
        "acl": "{\"administrators\": [{\"user\": \"slycat\"}], \"writers\": [], \"readers\": []}",
        "created": "2013-02-11T15:56:49.737775",
        "creator": "slycat",
        "description": "",
        "name": "CCA Model Test"
      },
      {
        "_id": "7784eee7431844d29e8a3b60a3d65df5",
        "acl": "{\"administrators\": [{\"user\": \"slycat\"}], \"writers\": [], \"readers\": []}",
        "created": "2013-02-11T15:56:42.961382",
        "creator": "slycat",
        "description": "",
        "name": "Generic Model Test"
      }
    ]


