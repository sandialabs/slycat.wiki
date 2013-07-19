### General

Slycat Analysis provides a Pythonic API for interactive exploratory analysis of
remote, multi-dimension, multi-attribute arrays.  Using Slycat Analysis, you
connect to a running Slycat Analysis Coordinator to create, load, and
manipulate arrays that are distributed across one-to-many Slycat Analysis
Workers for parallel computation.  Further, arrays are split into chunks that
are streamed through the system, so you can manipulate arrays that are larger
than the available system memory.

### Prerequisites

Slycat Analysis depends on the following:

* Python (http://www.python.org) - version 2.7.
* Numpy (http://www.numpy.org) - multidimensional array package for Python.
* Pyro4 (https://pypi.python.org/pypi/Pyro4) - version 4.20 or later - remote procedure call package for Python.

### Getting Started

* Clone the Slycat source code repository to the local machine:
        
        $ cd ~
        $ git clone https://github.com/sandialabs/slycat

* You will need to update your PYTHONPATH so Python can locate the Slycat packages, adding the following to your ~/.bashrc, ~/.bash_profile, or similar:

        export PYTHONPATH=~/slycat/packages:$PYTHONPATH

* In a new shell, start the Slycat Analysis Coordinator:

        $ cd slycat/analysis-server
        $ python slycat-analysis-coordinator.py
        2013-07-19 09:29:35,590 INFO slycat.analysis.coordinator: Listening on 127.0.0.1, nameserver listening on 127.0.0.1:9090
        2013-07-19 09:29:35,712 INFO slycat.analysis.worker: Locating nameserver at 127.0.0.1:9090
        2013-07-19 09:29:35,712 INFO slycat.analysis.worker: Locating nameserver at 127.0.0.1:9090
        2013-07-19 09:29:35,712 INFO slycat.analysis.worker: Locating nameserver at 127.0.0.1:9090
        2013-07-19 09:29:35,712 INFO slycat.analysis.worker: Locating nameserver at 127.0.0.1:9090
        2013-07-19 09:29:35,717 INFO slycat.analysis.worker: Listening on 127.0.0.1
        2013-07-19 09:29:35,719 INFO slycat.analysis.worker: Listening on 127.0.0.1
        2013-07-19 09:29:35,719 INFO slycat.analysis.worker: Listening on 127.0.0.1
        2013-07-19 09:29:35,725 INFO slycat.analysis.worker: Listening on 127.0.0.1
* The coordinator starts four Slycat Analysis Worker instances on the local machine, then waits for a client to connect and specify analysis tasks.
* In a second new shell, start an interactive Python interpreter and load the Slycat Analysis client packages, ready to connect to the coordinator:

        $ python
        >>> from slycat.analysis import *

### Next Steps

* You'll probably want to set PYTHONPATH in your shell startup scripts (.bash_profile, .bashrc, or similar) so you don't have to keep entering it manually at the command-line.
* The slycat-analysis-coordinator.py creates four local workers when it starts, a good default for typical hardware of today.  You can adjust this behavior by using the *--local-workers=n* command-line option to start *n* workers instead.
    * If you're running Slycat Analysis on a workstation with *n* CPU cores, you will likely want *n* workers.
    * If you're running Slycat Analysis on a cluster, you could use *--local-workers=0* to run the coordinator by itself on a service node, then start the workers manually on each compute node.