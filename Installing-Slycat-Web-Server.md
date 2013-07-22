### General

The following outlines how to install Slycat Web Server.  Typically, you will setup a single instance of Slycat Web Server to be shared among multiple members of your organization.  If you simply wish to evaluate Slycat, we recommend you try [[Using the Slycat Virtual Machine]] instead, which is much simpler.

Note: Because there will be many setup details that are specific to your circumstances (host OS, network configuration, etc) this documentation is necessarily vague.  In particular, we assume that you will be installing Slycat Web Server on a reasonably-recent GNU/Linux OS, that you know how to manage users, packages, and startup scripts for your system, and that you have the privileges to do so.  The following examples demonstrate installing Slycat Web Server on a Centos 6.4 64-bit OS. 

### As a user with sudo / root access:

* Add a "slycat" user.
* Add a "scidb" user.
* Setup the EPEL respository:

        $ wget http://ftp.riken.jp/Linux/fedora/epel/RPM-GPG-KEY-EPEL-6
        $ sudo rpm --import RPM-GPG-KEY-EPEL-6
        $ rm RPM-GPG-KEY-EPEL-6
        $ wget http://dl.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm
        $ sudo rpm -ivh epel-release-6-8.noarch.rpm

* Setup the scidb repository by creating `/etc/yum.repos.d/scidb.repo` containing the following:

        [scidb]
        name=SciDB
        baseurl=http://downloads.paradigm4.com/centos6.3/13.3/
        gpgcheck=1

* Get the latest packages with `sudo yum upgrade`.
* Install packaged prerequisites:

        $ sudo yum install couchdb git gcc gcc-c++ make
        zlib-devel bzip2-devel openssl-devel ncurses-devel
        openmpi-devel gcc-gfortran blas-devel lapack-devel
        gnome-system-monitor openldap-devel scidb-13.3-all-coord
        mlocate krb5-workstation readline-devel yajl-devel
        gnome-utils tk-devel

* Setup the CouchDB service to start automatically at boot.
* Initialize postgresql:

        $ sudo service postgresql initdb

* Setup postgresql trust authentication in /var/lib/pgsql/data/pg_hba.conf
* Restart postgresql.
* Setup the postgresql service to start automatically at boot.

### As user "slycat":

* Build Python 2.7 from source, installing it in ~/install/python:

        $ ./configure --prefix=/home/slycat/install/python --enable-shared
        $ make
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
        $ pip install nltk
        $ pip install shjson

* Build cmake 2.8.10, and install it to ~/install/cmake
* Add `export PATH=~/install/cmake/bin:$PATH` to ~/.bashrc
* Build Titan:

        $ git clone git@github.com:titan/titan.git
        $ mkdir titan-build
        $ cd titan
        $ git submodule update --init
        $ cd titan-build
        $ cmake ../titan
        Enable Module_Library_titanTrilinos, Module_Library_titanWeb, and Titan_WRAP_PYTHON
        $ make

* Add `export PYTHONPATH=~/build/titan/lib:~/build/titan/TPL/VTK/Wrapping/Python:~/build/titan/TPL/VTK/lib:$PYTHONPATH` to ~/.bashrc

* Clone the Slycat repo into ~/src:

        $ git clone https://github.com/sandialabs/slycat.git

* Add `export PYTHONPATH=~/src/slycat/packages:$PYTHONPATH` to ~/.bashrc
* Add scidb environment variables to ~/.bashrc:

        export SCIDB_VER=13.3
        export PATH=/opt/scidb/$SCIDB_VER/bin:/opt/scidb/$SCIDB_VER/share/scidb:$PATH
        export LD_LIBRARY_PATH=/opt/scidb/$SCIDB_VER/lib:$LD_LIBRARY_PATH
        export PYTHONPATH=/opt/scidb/$SCIDB_VER/lib:$PYTHONPATH

### As user scidb

* Create a new public/private keypair and setup password-less ssh connections to localhost:

        $ ssh-keygen
        <accept defaults>
        $ ssh-copy-id -i ~/.ssh/id_rsa.pub scidb@localhost

* Add scidb environment variables to ~/.bashrc:

        export SCIDB_VER=13.3
        export PATH=/opt/scidb/$SCIDB_VER/bin:/opt/scidb/$SCIDB_VER/share/scidb:$PATH
        export LD_LIBRARY_PATH=/opt/scidb/$SCIDB_VER/lib:$LD_LIBRARY_PATH
        export PYTHONPATH=/opt/scidb/$SCIDB_VER/lib:$PYTHONPATH

* Setup a default scidb cluster configuration:

        $ sudo cp /opt/scidb/13.3/etc/sample_config.ini /opt/scidb/13.3/etc/config.ini

* Setup a single-instance scidb cluster:

        $ sudo -u postgres /opt/scidb/13.3/bin/scidb.py init_syscat SingleInstance
        $ scidb.py initall SingleInstance
        $ scidb.py startall SingleInstance

* Setup scidb to start automatically at boot time, by adding it to /etc/rc.local:

        su - scidb bash -c "/opt/scidb/13.3/bin/scidb.py startall SingleInstance"

### As user slycat

* Configure the couchdb and scidb databases for use with Slycat:

        $ cd src/slycat/web-server
        $ python slycat-couchdb-setup.py
        $ python slycat-scidb-setup.py