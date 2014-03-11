### Overview

The Slycat *Timeseries Model* provides time series analysis based on clustering and comparative visualization of waveforms.  However, unlike [Creating a CCA Model](Create a CCA Model), you can't upload data for a Timeseries model using your web browser.  Instead, you'll use one Python script to synthesize some time series data in a format suitable for use with Slycat, and a second script to compute the model and push it to the Slycat Web Server.  This will demonstrate how Slycat's [[RESTful API]] can be used to control Slycat programmatically, so you can transform and upload your data using any language that supports HTTP networking.

### Generate Timeseries Data

* Within the Slycat Virtual Machine, use *Applications > System Tools > Terminal* to open a new shell.
* Switch to the Slycat source code directory containing sample client scripts:

        $ cd src/slycat/web-client

* The script for synthesizing data is designed to run in parallel, so start some parallel worker processes in the background:

        $ ipcluster start --daemonize

* Synthesize some time series data, organized for use with Slycat:

        $ python slycat-generate-hdf5-timeseries.py mydata

* The script creates a _mydata_ directory and populates it with a set of random input variables and ten output time series, each containing two variables (additional command line parameters are available to synthesize data of arbitrary size).

### Generate a Timeseries Model


* Run the slycat-demo-timeseries.py script, entering the password "slycat" when prompted, which synthesizes a collection of time series and uploads them to the Slycat Web Server, computing a new timeseries model:

        $ python slycat-demo-timeseries-model.py
        slycat password: 
        INFO - Uploading timeseries 0.
        INFO - Uploading times.
        INFO - Uploading variable 0.
        INFO - Uploading variable 1.
        INFO - Uploading timeseries 1.
        ...
        INFO - Your new model will be at https://localhost:8092/models/... when complete.

* Note that the push script has generated two output variables of ten timeseries each.

### View a Timeseries Model

* Point your web browser to the Slycat home page at https://localhost:8092 again.  Wait for the model icon in the *Worker Pane* to switch to a green check, if it hasn't already.
* Note that the push script created a new project, "Demo Timeseries Project".  Click on the project's name, and the browser opens the project page.
* In the project page, note that there is a new model entry named "Demo Timeseries Model".  Click on on the model's name, and the browser opens the timeseries page.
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

Now that you've created a CCA Model with the web interface and used a push script to generate a Timeseries Model, you can try performing your own custom analysis using [Slycat Analysis](Use Slycat Analysis).