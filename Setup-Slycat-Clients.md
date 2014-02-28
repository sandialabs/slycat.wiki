### General

Note: If you're new to Slycat and are here give it a try, please see [[Install Slycat]] instead.  The following outlines how to setup a client to compute models and send results to an existing Slycat web server.  If you don't already have a web server, you probably want to start with [[Setup Slycat Web Server]].

### As user root:

* Install prerequisites using your package manager:

        git
        zlib-devel
        bzip2-devel
        openssl-devel
        ncurses-devel
        blas-devel
        lapack-devel
#        openldap-devel 
#        readline-devel 
#        tk-devel
#        gcc-c++
#        libpng-devel
#        chromium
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

        $ pip install couchdb
        $ pip install paramiko
        $ pip install routes
        $ pip install pyopenssl
        $ pip install requests
        $ pip install numpy
        $ pip install scipy
        $ pip install python-ldap
        $ pip install Pyro4
        $ pip install nose
        $ pip install futures
        $ pip install ipython
        $ pip install pystache
<!--        $ CFLAGS="-I/home/slycat/install/hdf5/include" LDFLAGS="-L/home/slycat/install/hdf5/lib" pip install h5py -->
        $ pip install h5py
        $ pip install pyzmq
        $ pip install Jinja2
        $ pip install tornado
        $ pip install matplotlib

* Clone the Slycat repo into ~/src:

        $ git clone https://github.com/sandialabs/slycat.git

* Add `export PYTHONPATH=~/src/slycat/packages:$PYTHONPATH` to ~/.bashrc

