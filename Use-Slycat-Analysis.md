### Overview

Slycat Analysis provides a Python API for interactive exploratory analysis of
remote, multi-dimension, multi-attribute arrays.  Using Slycat Analysis, you
connect to a running Slycat Analysis Coordinator to create, load, and
manipulate arrays that are distributed across one-to-many Slycat Analysis
Workers for parallel computation.  Further, arrays are split into chunks that
are streamed through the system, so you can manipulate arrays that are larger
than the available system memory.

### Start Slycat Analysis

* Within the Slycat Virtual Machine, open a new shell and start the Slycat Analysis Coordinator:

        $ cd slycat/analysis-server
        $ python slycat-analysis-coordinator.py
        2013-07-19 09:29:35,590 INFO slycat.analysis.coordinator: Listening on 127.0.0.1, nameserver listening on 127.0.0.1:9090
        ...

* The coordinator starts several Slycat Analysis Worker instances on the local machine, then waits for a client to connect and specify analysis tasks.
* In a second new shell, start an interactive Python interpreter and load the Slycat Analysis client packages, ready to connect to the coordinator:

        $ python
        >>> from slycat.analysis.client import *

* Load a sample CSV file into an array and examine its properties:

        >>> cars = load("../data/cars.csv")
        >>> cars
        <406 element remote array with dimension: i and attributes: Model, MPG, Cylinders, ..., Acceleration, Year, Origin>

* Since this is a small array, use the scan() operator to view its contents:

        >>> scan(cars)
          {i} Model, MPG, Cylinders, Displacement, Horsepower, Weight, Acceleration, Year, Origin
        * {0} chevrolet chevelle malibu, 18.0, 8.0, 307.0, 130.0, 3504.0, 12.0, 70.0, 1.0
          {1} buick skylark 320, 15.0, 8.0, 350.0, 165.0, 3693.0, 11.5, 70.0, 1.0
          {2} plymouth satellite, 18.0, 8.0, 318.0, 150.0, 3436.0, 11.0, 70.0, 1.0
        ...
          {403} dodge rampage, 32.0, 4.0, 135.0, 84.0, 2295.0, 11.6, 82.0, 1.0
          {404} ford ranger, 28.0, 4.0, 120.0, 79.0, 2625.0, 18.6, 82.0, 1.0
          {405} chevy s-10, 31.0, 4.0, 119.0, 82.0, 2720.0, 19.4, 82.0, 1.0

* Combine the scan() and dimensions() operators to take a detailed look at the array's structure:

        >>> scan(dimensions(cars))
          {i} name, type, begin, end, chunk-size
        * {0} i, int64, 0, 406, 203

    Here you can see that the array has a single integer dimension "i", that the dimension encompasses the half-open range [0, 406), and that the dimension has been divided into "chunks", each with a maximum length of 203.

* Now, examine the array's attributes:

        >>> scan(attributes(cars))
          {i} name, type
        * {0} Model, string
          {1} MPG, string
          {2} Cylinders, string
          {3} Displacement, string
          {4} Horsepower, string
          {5} Weight, string
          {6} Acceleration, string
          {7} Year, string
          {8} Origin, string

   The array contains 9 attributes, each of which has a name and a type, all of which happen to be strings; in this case, because the source is a CSV file, which has no way to specify the types of its columns.

* Reload the CSV file, explicitly specifying the type of each column:

        >>> cars = load("../data/cars.csv", format="Sdddddddd")
        >>> scan(attributes(cars))
          {i} name, type
        * {0} Model, string
          {1} MPG, float64
          {2} Cylinders, float64
          {3} Displacement, float64
          {4} Horsepower, float64
          {5} Weight, float64
          {6} Acceleration, float64
          {7} Year, float64
          {8} Origin, float64

    Note that each attribute now has a reasonable type for the underlying data.

* Compute summary statistics on the array, starting with a simple count of array elements, and specify an alternate output format for the scan() operator:

        >>> scan(aggregate(cars, "count"), format="kv")
        * {i} = {0}
            count_Model = 406
            count_MPG = 398
            count_Cylinders = 406
            count_Displacement = 406
            count_Horsepower = 400
            count_Weight = 406
            count_Acceleration = 406
            count_Year = 406
            count_Origin = 406

    Note that the counts for the "MPG" and "Horsepower" attributes are less than 406 ... this reflects not-a-number (NaN) values in the source file.

* Compute an average for each array attribute:

        >>> scan(aggregate(cars, "avg"), format="kv")
        * {i} = {0}
            avg_Model = --
            avg_MPG = 23.5145728643
            avg_Cylinders = 5.47536945813
            avg_Displacement = 194.77955665
            avg_Horsepower = 105.0825
            avg_Weight = 2979.4137931
            avg_Acceleration = 15.5197044335
            avg_Year = 75.921182266
            avg_Origin = 1.56896551724

    Note that the MPG and Horsepower attributes have returned valid average values that ignore the NaNs in the source data.  Also, note that the "Model" attribute returned a null value, since an average can't be computed on a string.

### Next Steps

* Although you only manipulated a small array in simple ways in the preceding examples, keep in mind that the array you were manipulating was *remote* ... stored only on the workers, not in your client.  Thus, you can use Slycat Analysis to work with huge arrays that wouldn't fit in memory on your client, and you can increase the number of workers to make the computation faster.
* For this example you ran the Slycat Analysis coordinator, workers, and client all on the same (virtual) host.  For real-world problems, you would likely run them on a workstation with many cores or on separate machines in a cluster.
* Slycat Analysis contains thorough builtin documentation, accessible via standard Python help mechanisms.  For example, you can display detailed documentation for a specific operator:

        >>> help(scan)
        Help on function scan in module slycat.analysis.client:
        
        scan(*arguments, **keywords)
            Format the contents of an array, writing them to a stream.
            
            Signature: scan(source, format="dcsv", null_marker="--", separator=", ", stream=sys.stdout)
            
            Scanning an array is the easiest way to see its contents formatted for
            human-consumption.  Use the stream parameter to control where the formatted
            output is written, whether to stdout (the default), a file, or any other
            file-like object.
        ...

    You can also get help on every operator at once:

        >>> import slycat.analysis.client
        >>> help(slycat.analysis.client)

