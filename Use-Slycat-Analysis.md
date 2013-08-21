### Overview

Slycat Analysis provides a Python API for interactive exploratory analysis of
remote, multi-dimension, multi-attribute arrays.  Using Slycat Analysis, you
connect to a running Slycat Analysis Coordinator to create, load, and
manipulate arrays that are distributed across one-to-many Slycat Analysis
Workers for parallel computation.  Further, arrays are split into chunks that
are streamed through the system, so you can manipulate arrays that are larger
than the available system memory.

### Start Slycat Analysis

* Within the Slycat Virtual Machine, open a new shell and start the Slycat Analysis Coordinator:

        $ cd slycat/analysis-server
        $ python slycat-analysis-coordinator.py
        2013-07-19 09:29:35,590 INFO slycat.analysis.coordinator: Listening on 127.0.0.1, nameserver listening on 127.0.0.1:9090
        ...

* The coordinator starts several Slycat Analysis Worker instances on the local machine, then waits for a client to connect and specify analysis tasks.
* In a second new shell, start an interactive Python interpreter and load the Slycat Analysis client packages, ready to connect to the coordinator:

        $ python
        >>> from slycat.analysis.client import *

* Load a sample CSV file and examine its properties:

        >>> autos
        <406 element remote array with dimension: i and attributes: Model, Origin, Year, ..., Displacement, Horsepower, MPG>
        >>> autos.shape
        (406,)
        >>> autos.dimensions
        [{'end': 406, 'begin': 0, 'type': 'int64', 'name': 'i', 'chunk-size': 203}]
        >>> autos.attributes
        [{'type': 'string', 'name': 'Model'}, {'type': 'string', 'name': 'Origin'}, {'type': 'string', 'name': 'Year'}, {'type': 'string', 'name': 'Cylinders'}, {'type': 'string', 'name': 'Acceleration'}, {'type': 'string', 'name': 'Displacement'}, {'type': 'string', 'name': 'Horsepower'}, {'type': 'string', 'name': 'MPG'}]

### Next Steps

* When it starts, the slycat-analysis-coordinator.py creates a local worker for each CPU core on the host, a good default for today's hardware.  You can adjust this behavior by using the *--local-workers=n* command-line option to start *n* workers instead.  If you're running Slycat Analysis on a cluster, you could use *--local-workers=0* to run the coordinator by itself on a service node, then start workers manually on each compute node.