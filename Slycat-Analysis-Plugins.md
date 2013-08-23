### Overview

All of the operators in Slycat Analysis are implemented as *plugins* that are dynamically loaded at runtime.  This makes it easy to add new functionality to Slycat Analysis, including site-specific functionality that you might not wish to contribute to the upstream Slycat Analysis sources.

### Locating Plugins

At startup, plugin files (which are simply Python .py files) are automatically loaded from the *packages/slycat/analysis/plugins* directory located in the Slycat source tree.  If you write a plugin that you plan to contribute to the Slycat project, you should author it in that directory.

If you wish to load additional plugins from outside the Slycat source tree, add one-or-more colon-separated directories to the SLYCAT_ANALYSIS_EXTRA_PLUGINS environment variable before starting Slycat Analysis, and plugins will be loaded from those directories at startup.

Note that plugins typically must be loaded by the client, coordinator, and all workers in order to function, so you'll need to ensure that they're distributed accordingly, and that SLYCAT_ANALYSIS_EXTRA_PLUGINS is correctly set for each process.

### Plugin Structure

Typically, a plugin will require code that runs on the client and code that runs on the workers.  Client-side code provides the user-visible interface to an array operator including a function for users to call, documentation, and argument-validation.  Worker-side code implements the functionality of an array operator, including code to describe a remote array's dimensions and attributes, and code to iterate over its contents.

Some plugin operators such as *scan()* and *values()* only require client-side functionality, and can omit worker-side code altogether.

Plugins may occasionally need to specify coordinator-specific code, but this is rare.

### Loading Plugins

When a plugin is loaded, whether by the client, coordinator, or workers, the plugin's .py file is opened using the Python *imp.load_module()* function.  This means that any module-level code will be executed immediately.  You can see this at work by creating a *hello.py* file in *packages/slycat/analysis/plugins* with the following contents:

    print "Hello, World!"

Now, start the Slycat Analysis coordinator and you should see "Hello, World!" printed to the console multiple times, once for the coordinator and once for each worker started by the coordinator.  Similarly, if you start Python and import the Slycat client code:

    >>> from slycat.analysis.client import *
    Hello, World!

... you will see that the plugin has also been loaded by the client.

Once the plugin module has been loaded, one of several optional *registration functions* will be called.  If the module contains a *register_client_plugin(context)* function, it will be called when the plugin is loaded by the client.  Similarly, *register_coordinator_plugin(context)* and *register_worker_plugin(context)* functions will be called if the plugin is loaded by the coordinator or a worker, respectively.  The optional *finalize_plugins(context)* function will be called on the client after every plugin has been loaded.  To see the registration functions in action, modify *hello.py* to contain the following:

    def register_client_plugin(context):
      print "register_client_plugin()"
    
    def register_coordinator_plugin(context):
      print "register_coordinator_plugin()"
    
    def register_worker_plugin(context):
      print "register_worker_plugin()"
    
    def finalize_plugins(context):
      print "finalize_plugins()"

And restart the Slycat processes.  You should see "register_coordinator_plugin()" printed once, "register_worker_plugin()" printed once for every worker started, and you should see

    >>> from slycat.analysis.client import *
    register_client_plugin()
    finalize_plugins()

on the client.

### Registering Plugin Functions

As their names imply, the various plugin registration functions give typical plugins an opportunity to *register* their functionality with Slycat, making it accessible to end-users.  In particular, plugins register *plugin functions* that can be called by the client.  As an example, change *hello.py* again to match the following:

    def register_client_plugin(context):
      def hello(connection):
        """Prints a cheerful message."""
        print "Hello, World!"
      context.register_plugin_function("hello", hello)

Restart the coordinator and workers, and start the client:

    >>> from slycat.analysis.client import *
    >>> hello()
    Hello, World!
    >>> help(hello)

The plugin has defined a new function "hello" and registered it with Slycat so the function can be called by users, and is also accessible via the Python builtin help system.  Simple as this example is, it is the basis for all functionality in Slycat Analysis: plugins register functions at startup, and users call those functions (directly or indirectly) at runtime.  For a typical operator, the plugin registers worker functions that create array objects to perform computation, and client functions that call those worker functions remotely from the client.  As an example change *hello.py* again to the following:

    def register_client_plugin(context):
      def hello(connection):
        """Prints a cheerful (but remote) message."""
        connection.call_worker_plugin_function("hello")
      context.register_plugin_function("hello", hello)

    def register_worker_plugin(context):
      def hello(factory, worker_index):
        print "Worker %s: Hello, World!" % worker_index
      context.register_plugin_function("hello", hello)

Restart the Slycat Analysis processes, and call the *hello()* function again:

    >>> from slycat.analysis.client import *
    >>> hello()

This time, the client-side *hello()* function doesn't print anything - instead, it calls the worker-side *hello()* function on every worker, so you should see a message printed by each of your workers:

    Worker 0: Hello, World!
    Worker 1: Hello, World!
    ...

Note that the remote plugin functions are executed simultaneously and asynchronously, so the messages may be printed in a different order on your system.

You may have noticed that the client-side plugin function has a "connection" argument that we haven't used yet, and that the worker-side plugin function has an unused "factory" argument, along with a "worker_index" argument that identifies which worker is executing the plugin code.  We'll put these extra arguments to use shortly.
 
### Logging

