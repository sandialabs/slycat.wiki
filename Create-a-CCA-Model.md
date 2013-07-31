### Overview

In Slycat, we perform an analysis by ingesting data and creating a *model*.  As one example, Slycat provides Canonical Correlation Analysis (CCA) to model relationships between a set of input and output metrics.  Before creating a CCA model however, we must create a *project*, which is used to organize and control access to models.

### Creating a Project

* Within the Slycat Virtual Machine, point a web browser to the Slycat web server at http://localhost:8092.
* Click *Add New Project*, enter "MyProject" as the project name, and click *Create Project".
* The browser switches to a separate page for the new project.

### Generating a CCA Model

* In the project page, click the *Local CCA* button.  Local CCA is an analysis performed on a file uploaded from (i.e. local to) the web browser.
* In the *Local File CCA Model* wizard, enter "MyCCA" as the model name and click *Next*.
* Choose the */home/slycat/src/slycat/data/automobiles.csv* file and click the *Next* button.  This file contains data describing 406 different types of automobile in CSV format.
* A list of the variables (columns) from the uploaded file appears, with two columns of checkboxes, allowing you to designate each variable as in input, an output, or neither.  Use the checkboxes to select "Year", "Cylinders" and "Displacement" as inputs, and "Acceleration", "Horsepower", and "MPG" as outputs.
* Check the "Scale inputs to unit variance." checkbox, and click *Next*.
* A popup window appears, letting you know that model generation has begun.

### Viewing a CCA Model


