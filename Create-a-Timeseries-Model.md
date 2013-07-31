### Overview

The Slycat *Timeseries Model* provides time series analysis based on clustering and comparative visualization of waveforms.  However, unlike [Creating a CCA Model](Create a CCA Model), Slycat doesn't have a browser interface for creating Timeseries models.  Instead, you'll use a Python-based *push script* to synthesize timeseries data and push it to the Slycat Web Server for computation.  This is just one example of how Slycat's [[RESTful API]] can be used to control Slycat programmatically from any language that supports HTTP networking.

### Generating a Timeseries Model

* Within the Slycat Virtual Machine, use *Applications > System Tools > Terminal* to open a new shell.
* Switch to the Slycat source code directory containing sample client scripts:

        $ cd src/slycat/web-client

* Run the slycat-demo-timeseries.py script, which synthesizes a collection of time series and uploads them to the Slycat Web Server, computing a new timeseries model:

        $ python slycat-demo-timeseries-model.py --no-verify




 