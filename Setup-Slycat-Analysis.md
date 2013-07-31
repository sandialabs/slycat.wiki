### Overview

This page outlines the process to install Slycat Analysis on your own hardware.  If you're new to Slycat and just want to take it for a test run, we recommend you try [Installing the Slycat Virtual Machine](Install Slycat) instead.

These instructios cover installation for Slycat Analysis *only*.  See [[Setup Slycat Web Server]] if you want to do a full Slycat installation with web server.

### Prerequisites

To install Slycat Analysis you'll need the following installed on every machine that will run Slycat Analysis (whether as a client, coordinator, or worker):

* Python 2.7 - http://www.python.org
* Numpy multidimensional arrays for Python - http://www.numpy.org
* Pyro4 4.20 or later - remote procedure calls for Python - https://pypi.python.org/pypi/Pyro4

### Install Slycat Analysis

* On each machine, clone the Slycat source code repository:
        
        $ cd ~
        $ git clone https://github.com/sandialabs/slycat

* You will need to update your PYTHONPATH so Python can locate the Slycat packages, adding the following to your ~/.bashrc, ~/.bash_profile, or similar:

        export PYTHONPATH=~/slycat/packages:$PYTHONPATH

