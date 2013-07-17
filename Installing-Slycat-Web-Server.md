<!--
### General

* Create a new VM in VMWare.
* Choose a larger disk size than the default, e.g. 512GB.
* Install CentOS/RHEL 6.3 64-bit.

### As root

* Add a "slycat" user.
* Add a "scidb" user.
* Use visudo to allow sudo privileges to the wheel group.
* Add user slycat to the wheel group.

### As user slycat

* Setup automatic proxy configuration via http://www.prod.sandia.gov/config/autoproxy.pac
* Add `proxy=http://wwwproxy.sandia.gov:80` to `/etc/yum.conf`
* Add `export http_proxy=wwwproxy.sandia.gov:80` and `export https_proxy=wwwproxy.sandia.gov:80` to ~/.bashrc.
* Install the SSL interception certificates from firefox.sandia.gov.
* Install the Firebug and Web Developer Firefox add-ons.
* Setup the EPEL respository:

        $ wget http://ftp.riken.jp/Linux/fedora/epel/RPM-GPG-KEY-EPEL-6
        $ sudo rpm --import RPM-GPG-KEY-EPEL-6
        $ rm RPM-GPG-KEY-EPEL-6
        $ wget http://dl.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm
        $ sudo rpm -ivh epel-release-6-8.noarch.rpm

* Edit /etc/yum.repos.d/epel, replacing "https" with "http"
* Setup the scidb repository by creating `/etc/yum.repos.d/scidb.repo` containing the following:

        [scidb]
        name=SciDB
        baseurl=http://downloads.paradigm4.com/centos6.3/13.1/
        gpgcheck=1

* Get the latest packages with `sudo yum upgrade`.
* Install the VMWare Tools, accepting all the defaults.
* Install packaged prerequisites:

        $ sudo yum install couchdb git gcc gcc-c++ make
        zlib-devel bzip2-devel openssl-devel ncurses-devel
        openmpi-devel gcc-gfortran blas-devel lapack-devel
        gnome-system-monitor openldap-devel scidb-all-coord
        mlocate krb5-workstation readline-devel yajl-devel
        gnome-utils

* Install Google Chrome.
* Setup the CouchDB service to start automatically at boot.
* Build Python 2.7 from source, installing it in ~/install/python:

        $ ./configure --prefix=/home/slycat/install/python --enable-shared
        $ make
        $ make install

* Add `export PATH=~/install/python/bin:$PATH` to ~/.bashrc
* Add `export LD_LIBRARY_PATH=~/install/python/lib:$LD_LIBRARY_PATH` to ~/.bashrc
* Install Python distribute:

        $ curl -O http://pypi.python.org/packages/source/d/distribute/distribute-0.6.35.tar.gz
        $ tar -xzvf distribute-0.6.35.tar.gz
        $ cd distribute-0.6.35
        $ python setup.py install

* Install pip:

        $ curl -O https://raw.github.com/pypa/pip/master/contrib/get-pip.py
        $ python get-pip.py

* Install Python prerequisites:

        $ pip install couchdb
        $ pip install paramiko
        $ pip install routes
        $ pip install pyopenssl
        $ pip install requests
        $ pip install scipy
        $ pip install python-ldap
        $ pip install nltk
        $ pip install shjson

* Build cmake 2.8.10, and install it to ~/install/cmake
* Add `export PATH=~/install/cmake/bin:$PATH` to ~/.bashrc
* Build Titan:

        $ git clone git@github.srn.sandia.gov:titan/titan.git
        $ mkdir titan-build
        $ cd titan
        $ git submodule update --init
        $ cd titan-build
        $ cmake ../titan
        Enable Module_Library_titanTrilinos, Module_Library_titanWeb, and Titan_WRAP_PYTHON
        $ make

* Add `export PYTHONPATH=~/build/titan/lib:~/build/titan/TPL/VTK/Wrapping/Python:~/build/titan/TPL/VTK/lib:$PYTHONPATH` to ~/.bashrc

* Setup a public/private ssh key, and ensure it's installed in your profile at github.srn.sandia.gov.
* Clone the Slycat repo into ~/src:

        $ git clone git@github.srn.sandia.gov:slycat/slycat-snl.git

* Add `export PYTHONPATH=~/src/slycat-snl/slycat/packages:$PYTHONPATH` to ~/.bashrc
* Configure the firewall to block all incoming connections.
* Update the locate database:

        $ sudo updatedb

* Initialize postgresql:

        $ sudo service postgresql initdb

* Setup postgresql trust authentication in /var/lib/pgsql/data/pg_hba.conf
* Restart postgresql.
* Setup the postgresql service to start automatically at boot.
* Add scidb environment variables to ~/.bashrc:

        export SCIDB_VER=13.1
        export PATH=/opt/scidb/$SCIDB_VER/bin:/opt/scidb/$SCIDB_VER/share/scidb:$PATH
        export LD_LIBRARY_PATH=/opt/scidb/$SCIDB_VER/lib:$LD_LIBRARY_PATH
        export PYTHONPATH=/opt/scidb/$SCIDB_VER/lib:$PYTHONPATH

### As user scidb

* Create a new public/private keypair and setup password-less ssh connections to localhost:

        $ ssh-keygen
        <accept defaults>
        $ ssh-copy-id -i ~/.ssh/id_rsa.pub scidb@localhost

* Add scidb environment variables to ~/.bashrc:

        export SCIDB_VER=13.1
        export PATH=/opt/scidb/$SCIDB_VER/bin:/opt/scidb/$SCIDB_VER/share/scidb:$PATH
        export LD_LIBRARY_PATH=/opt/scidb/$SCIDB_VER/lib:$LD_LIBRARY_PATH
        export PYTHONPATH=/opt/scidb/$SCIDB_VER/lib:$PYTHONPATH

* Setup a default scidb cluster configuration:

        $ cp /opt/scidb/13.1/etc/sample_config.ini /opt/scidb/13.1/etc/config.ini

* Setup a single-instance scidb cluster:

        $ sudo -u postgres /opt/scidb/13.1/bin/scidb.py init_syscat SingleInstance
        $ scidb.py initall SingleInstance
        $ scidb.py startall SingleInstance

* Setup scidb to start automatically at boot time, by adding to /etc/rc.local:

        su - scidb bash -c "/opt/scidb/13.2/bin/scidb.py startall SingleInstance"

### As user slycat

* Configure the couchdb and scidb databases for use with Slycat:

        $ cd slycat-snl/slycat/web-server
        $ python slycat-couchdb-setup.py
        $ python slycat-scidb-setup.py
-->