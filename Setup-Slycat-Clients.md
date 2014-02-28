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

### Storage
* Install prerequisites using your package manager:

        git
        zlib-devel
        bzip2-devel
        openssl-devel
        ncurses-devel
        blas-devel
        lapack-devel
        hdf5-devel

### As a regular system user:

* Ensure you have Python 2.7.  I generally prefer to build it from source, installing it to ~/install/python:

        $ ./configure --prefix=/home/username/install/python --enable-shared
        $ make install

* Add `export PATH=~/install/python/bin:$PATH` to ~/.bashrc
* Add `export LD_LIBRARY_PATH=~/install/python/lib:$LD_LIBRARY_PATH` to ~/.bashrc
* Verify that the above environment takes effect in your shell before proceeding.
* Install Python setuptools:

        $ wget https://bitbucket.org/pypa/setuptools/downloads/ez_setup.py -O - | python

* Install pip:

        $ curl -O https://raw.github.com/pypa/pip/master/contrib/get-pip.py
        $ python get-pip.py

* Install Python prerequisites:

        $ pip install pyopenssl
        $ pip install scipy
        $ pip install futures
        $ pip install ipython
        $ pip install h5py

* Clone the Slycat repo into ~/src:

        $ git clone https://github.com/sandialabs/slycat.git

* Add `export PYTHONPATH=~/src/slycat/packages:$PYTHONPATH` to ~/.bashrc

