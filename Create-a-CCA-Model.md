### Overview

In Slycat, we perform an analysis by ingesting data and creating a *model*.  As one example, Slycat provides Canonical Correlation Analysis (CCA) to model relationships between a set of input and output metrics.  Before creating a CCA model however, we must create a *project*, which is used to organize and control access to models.

### Creating a Project

* Within the Slycat Virtual Machine, point a web browser to the Slycat web server at http://localhost:8092.
* Click *Add New Project*, enter "MyProject" as the project name, and click *Create Project*.
* The browser switches to a separate page for the new project.

### Generating a CCA Model

* In the project page, click the *Local CCA* button.  Local CCA is an analysis performed on a file uploaded from (i.e. local to) the web browser.
* In the *Local File CCA Model* wizard, enter "MyCCA" as the model name and click *Next*.
* Choose the */home/slycat/src/slycat/data/automobiles.csv* file and click the *Next* button.  This file contains data describing 406 different types of automobile in CSV format.
* A list of the variables (columns) from the uploaded file appears, along with two columns of checkboxes, allowing you to designate each variable as in input, an output, or neither.  Use the checkboxes to select "Year", "Cylinders" and "Displacement" as inputs, and "Acceleration", "Horsepower", and "MPG" as outputs.
* Enable the "Scale inputs to unit variance." checkbox, and click *Next*.
* A popup window appears, letting you know that model generation has begun.

### Waiting for Model Completion

* The time to compute models can vary from seconds to days, depending on the complexity of the model and the data. For this reason, Slycat computes models in the background, allowing you to:
    * Continue interacting with existing projects and models.
    * Create more than one model at a time.
    * Cancel model computation if you decide a model is unneeded.
* To help you keep track of multiple models in varying states of completion, Slycat provides a *Worker Pane* across the top of the browser window, where each active model appears as an icon:
    * Models that are being computed will have a gear icon or a circular progress bar icon.
    * Models that completed successfully will have a green check icon.
    * Models that failed will have a red *X* icon.

### Viewing a CCA Model

* Wait for the model icon in the Worker Pane to become a green checkmark.  Hover over the icon to reveal a small popup and click the *View* link.  The browser will switch to a separate page containing the new model.
* The bottom half of the model page features a table containing the raw data used to compute the model.  Input variables are color-coded green, output variables are color-coded purple, and unused variables are color-coded white.
* ...

### Next Steps

Now that you've created your first CCA model it's time to [[Create a Timeseries Model]].

 