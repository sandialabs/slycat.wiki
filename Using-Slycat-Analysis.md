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

* Python 2.7 (http://www.python.org)
* Numpy (http://www.numpy.org) - multidimensional array package for Python.
* Pyro4 4.20 or later (https://pypi.python.org/pypi/Pyro4) - RPC package for Python.

### Getting Started

* Clone the Slycat source code repository to the local machine:
        
        $ cd ~
        $ git clone https://github.com/sandialabs/slycat

* In one shell, start an instance of the Slycat Analysis Coordinator, adjusting your PYTHONPATH so Python can locate the Slycat packages:

        $ cd slycat/analysis-server
        $ PYTHONPATH=~/slycat/packages:$PYTHONPATH python slycat-analysis-coordinator.py

* In a second shell, start an interactive Python interpreter, ready to connect to the coordinator:

        $ PYTHONPATH=~/slycat/packages:$PYTHONPATH python

### Next Steps

* You'll probably want to set PYTHONPATH in your shell startup scripts (.bash_profile, .bashrc, or similar) so you don't have to keep typing it at the command-line.
