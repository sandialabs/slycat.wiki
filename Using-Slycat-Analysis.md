# General

Slycat Analysis provides a Pythonic API for interactive exploratory analysis of
remote, multi-dimension, multi-attribute arrays.  Using Slycat Analysis, you
connect to a running Slycat Analysis Coordinator to create, load, and
manipulate arrays that are distributed across one-to-many Slycat Analysis
Workers for parallel computation.  Further, arrays are split into chunks that
are streamed through the system, so you can manipulate arrays that are larger
than the available system memory.

# Prerequisites

Slycat Analysis depends on the following:

* Python 2.7 (http://www.python.org)
* Numpy (http://www.numpy.org) - multidimensional array package for Python.
* Pyro4 4.20 or later (https://pypi.python.org/pypi/Pyro4) - RPC package for Python.

# Usage

