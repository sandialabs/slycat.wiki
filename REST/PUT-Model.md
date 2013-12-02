### Description

Modifies a model.  Callers may change the model name, change the model description, or change the model state (with limitations).  Allowed model state transitions are:

* waiting -> running
* waiting -> closed
* finished -> closed

### Requests

#### Syntax

    PUT /models/(mid)

#### Accepts

application/json

### See Also

* [[GET Model]]
* [[POST Model Finish]]
* [[DELETE Model]]