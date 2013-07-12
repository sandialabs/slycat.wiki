Slycat includes a Python package to simplify writing custom clients.  Custom clients are often required to handle data ingestion, performing extraction and transformation of your specific data formats into a form usable by Slycat.

### Installation

First, the Slycat package requires Python 2.6 or better, so make sure you have an appropriate version:

    $ python --version
    2.7.3

Second, the Slycat packages has a dependency on the Python "Requests" package, which is simplifies HTTP communication.  Requests is a popular addition to Python, so you may already have a copy, but if you don't, you'll need to install it.  Depending on your OS and package management, there are many possible ways to obtain Requests:

* pip install requests
* easy_install requests
* yum install python-requests # If you're using RHEL / CentOS
* ...

To use the functionality provided by the Slycat Python package, you need to obtain a copy of it - typically by cloning the slycat repository from git:

    $ cd ~/src
    $ git clone git@github.com:sandialabs/slycat.git

Once you've cloned the repository, you need to tell Python where to find the Slycat package.  The easiest way to do this is to add the slycat/packages directory to your PYTHONPATH environment variable:

    $ export PYTHONPATH=~/src/slycat/packages:$PYTHONPATH

Now, you can run scripts that use the Slycat package.

### See Also

* [[RESTful API]] - Details the underlying Slycat HTTP API, which can be used with any programming language.
