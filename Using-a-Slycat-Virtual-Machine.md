Coming soon ... we will provide a virtual machine image with Slycat and all its dependencies pre-installed that can be run using [VirtualBox](https://www.virtualbox.org).

<!--
Slycat™ is distributed as a virtual machine, so a hypervisor first needs to be installed on which to run it.  We have been using [VirtualBox] (https://www.virtualbox.org), which is open source.  Once VirtualBox is installed:

* Start VirtualBox.
* From the File drop down menu select _Import Appliance_. 
* Click the _Open appliance_ button and browse to your download of the Slycat™ VM (.ova).
* Select the Slycat™ VM and click the _Open_ button.
* Click the _Next_ button.
* The default _Appliance settings_ should now be displayed.  If desired, the settings can be modified to more closely reflect your hardware capabilities (in particular, the number of CPUs and the RAM).
* Once you are satisfied with the virtual system description, click the _Import_ button.
* A progress bar will appear showing the percentage of the virtual disk image that has been imported (this will take awhile).
* When the importation is finished, the Slycat™ VM will appear on the left in the VirtualBox Manager.  It is 
  selected and _Powered Off_. 

Starting the Slycat™ Server
---------------------------

Before using Slycat™, you will need to start the Slycat™ server on the VM.  This will need to be done every time you start the system or that the system returns from hibernation:

* In the VirtualBox Manager window, select the Slycat™ VM and click on the green _Start_ arrow to power it on.
* A login panel will appear.  Select the _slycat_ user and give it _slycat_ as the password.
* Once you are logged in, open a terminal window.  In the window, type the following:
* _$ cd src/slycat/Server_
* _$ python slycat-server.py_
* Do not close the terminal window or you will kill the Server process.
* Open a browser (both Chrome and Firefox are included in the VM).
* An authentication window will ask for a username and password. Enter _slycat_ for both.
* Slycat™'s Projects page will open in the browser.  
-->