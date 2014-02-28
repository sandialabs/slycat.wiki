### General

Note: If you're new to Slycat and are here give it a try, please see [[Install Slycat]] instead.  The following outlines how to setup a client to compute models and send results to an existing Slycat web server.  If you don't already have a web server, you probably want to start with [[Setup Slycat Web Server]].

### Prerequisites

You'll need to install the following with your system package manager:

* git
* python 2.7

Further, you'll need the following Python modules, using either your system package manager or pip:

* requests
* numpy
* futures
* h5py
* ipython
* pyzmq
* scipy

### Setup Slycat Clients

Clone the Slycat repo:

        $ cd
        $ git clone https://github.com/sandialabs/slycat.git

Add `export PYTHONPATH=~/slycat/packages:$PYTHONPATH` to ~/.bashrc so client scripts can access the Slycat client library.

