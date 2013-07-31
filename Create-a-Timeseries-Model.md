### Overview

The Slycat *Timeseries Model* provides time series analysis based on clustering and comparative visualization of waveforms.  However, unlike [Creating a CCA Model](Create a CCA Model), Slycat doesn't have a browser interface for creating Timeseries models.  Instead, you'll use a Python-based *push script* to synthesize timeseries data and push it to the Slycat Web Server for computation.  This is just one example of how Slycat's [[RESTful API]] can be used to control Slycat programmatically from any language that supports HTTP networking.

### Generating a Timeseries Model

* Within the Slycat Virtual Machine, use *Applications > System Tools > Terminal* to open a new shell.
* Switch to the Slycat source code directory containing sample client scripts:

        $ cd src/slycat/web-client

* Run the slycat-demo-timeseries.py script, entering the password "slycat" when prompted, which synthesizes a collection of time series and uploads them to the Slycat Web Server, computing a new timeseries model:

        $ python slycat-demo-timeseries-model.py --no-verify
        slycat password: 
        Generating output variable b0.
          Generating timeseries 0.
          Generating timeseries 1.
          Generating timeseries 2.
          Generating timeseries 3.
          Generating timeseries 4.
          Generating timeseries 5.
          Generating timeseries 6.
          Generating timeseries 7.
          Generating timeseries 8.
          Generating timeseries 9.
        Generating output variable b1.
          Generating timeseries 0.
          Generating timeseries 1.
          Generating timeseries 2.
          Generating timeseries 3.
          Generating timeseries 4.
          Generating timeseries 5.
          Generating timeseries 6.
          Generating timeseries 7.
          Generating timeseries 8.
          Generating timeseries 9.
        Your new model will be at https://localhost:8092/models/bbb5888c29ec48c182d6e240129cabdf when complete.

 