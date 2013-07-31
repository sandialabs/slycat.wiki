### General

Note: If you're new to Slycat and are here give it a try, please see [[Install Slycat]] instead.  The following outlines how we setup the Slycat Web Server when we build the a custom Slycat virtual machine.  It's intended as a reference for advanced users who are interested in setting-up Slycat, customized for their own hardware.  

### Create the Virtual Machine

* We used VirtualBox to create a new VM and installed CentOS 6.4 64-bit as the OS.

### As user root:

* Add a "slycat" user.
* Add a "scidb" user.
* Setup the EPEL respository:

        $ wget http://dl.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm
        $ rpm -ivh epel-release-6-8.noarch.rpm

* Setup the Chromium repository:

        $ cd /etc/yum.repos.d
        $ wget http://people.centos.org/hughesjr/chromium/6/chromium-el6.repo

* Setup the scidb repository by creating `/etc/yum.repos.d/scidb.repo` containing the following:

        [scidb]
        name=SciDB
        baseurl=http://downloads.paradigm4.com/centos6.3/13.3/
        gpgcheck=1

* Get the latest packages with `yum upgrade`.
* Install packaged prerequisites:

        $ yum install couchdb
        $ yum install git
        $ yum install scidb-13.3-all-coord
        $ yum install zlib-devel
        $ yum install bzip2-devel
        $ yum install openssl-devel
        $ yum install ncurses-devel
        $ yum install blas-devel
        $ yum install lapack-devel
        $ yum install openldap-devel 
        $ yum install readline-devel 
        $ yum install tk-devel
        $ yum install gcc-c++
        $ yum install libpng-devel
        $ yum install chromium

* Start the CouchDB service and set it up to start automatically at boot:

        $ /etc/init.d/couchdb start
        $ /sbin/chkconfig couchdb on

* Initialize postgresql:

        $ /etc/init.d/postgresql initdb

* Setup postgresql trust authentication in /var/lib/pgsql/data/pg_hba.conf
* Restart postgresql.
* Setup the postgresql service to start automatically at boot:

        $ /sbin/chkconfig postgresql on

### As user "scidb":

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

        $ cp /opt/scidb/13.3/etc/sample_config.ini /opt/scidb/13.3/etc/config.ini

* Setup a single-instance scidb cluster:

        $ sudo -u postgres /opt/scidb/13.3/bin/scidb.py init_syscat SingleInstance
        $ scidb.py initall SingleInstance
        $ scidb.py startall SingleInstance

* Setup scidb to start automatically at boot time, by adding it to /etc/rc.local:

        su - scidb bash -c "/opt/scidb/13.3/bin/scidb.py startall SingleInstance"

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
        $ pip install matplotlib
        $ pip install Pyro4
        $ pip install nose

* Clone the Slycat repo into ~/src:

        $ git clone https://github.com/sandialabs/slycat.git

* Add `export PYTHONPATH=~/src/slycat/packages:$PYTHONPATH` to ~/.bashrc
* Add scidb environment variables to ~/.bashrc:

        export SCIDB_VER=13.3
        export PATH=/opt/scidb/$SCIDB_VER/bin:/opt/scidb/$SCIDB_VER/share/scidb:$PATH
        export LD_LIBRARY_PATH=/opt/scidb/$SCIDB_VER/lib:$LD_LIBRARY_PATH
        export PYTHONPATH=/opt/scidb/$SCIDB_VER/lib:$PYTHONPATH

* Configure the couchdb and scidb databases for use with Slycat:

        $ cd src/slycat/web-server
        $ python slycat-couchdb-setup.py
        $ python slycat-scidb-setup.py