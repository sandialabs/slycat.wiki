### Overview

The Slycat *Timeseries Model* provides time series analysis based on clustering and comparative visualization of waveforms.  However, unlike [Creating a CCA Model](Create a CCA Model), Slycat doesn't have a browser interface for creating Timeseries models.  Instead, you'll use a Python-based *push script* to synthesize timeseries data and push it to the Slycat Web Server for computation.  This is just one example of how Slycat's [[RESTful API]] can be used to control Slycat programmatically from any language that supports HTTP networking.

### Generate a Timeseries Model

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

* Note that the push script has generated two output variables b0 and b1, with ten timeseries each.

### View a Timeseries Model

* Point your web browser to the Slycat home page at https://localhost:8092 again.  Wait for the model icon in the *Worker Pane* to switch to a green check, if it hasn't already.
* Note that the push script created a new project, "Timeseries Serial Model Test".  Click on the project's name, and the browser opens the project page.
* In the project page, note that there is a new model entry named "Model".  Click on on the model's name, and the browser opens the timeseries page.
* At the top of the page there is a list of output variables.
* At page left is a hierarchical clustering of the output variable timeseries, displayed as a dendrogram.
* At page right the raw output timeseries are plotted.
* At the bottom of the page is a table containing raw input data.

### Interact with a Timeseries Model

* Click on an output variable name at the top of the page to select that output, updating the rest of the interface.
* Click variable names in the raw input table to color timeseries using that variable.
* Click individual raw input table rows or shift-click ranges of rows to highlight the corresponding timeseries.
* Click nodes in the dendrogram to display only those waveforms.
* Double-click nodes in the dendrogram to expand / collapse their children.

### Next Steps

Now that you've [Created a CCA Model](Create a CCA Model) with the web interface and used a push script to generate a Timeseries Model, you may want to perform your own custom analysis using [Slycat Analysis](Use Slycat Analysis).