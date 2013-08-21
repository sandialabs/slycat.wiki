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

        >>> autos
        <406 element remote array with dimension: i and attributes: Model, Origin, Year, ..., Displacement, Horsepower, MPG>

* Since this is a small array, use the scan() operator to view its contents:

        >>> scan(autos)
          {i} Model, Origin, Year, Cylinders, Acceleration, Displacement, Horsepower, MPG
        * {0} chevrolet chevelle malibu, USA, 70, 8, 12, 307, 130, 18
          {1} buick skylark 320, USA, 70, 8, 11.5, 350, 165, 15
          {2} plymouth satellite, USA, 70, 8, 11, 318, 150, 18
        ...
          {403} dodge rampage, USA, 82, 4, 11.6, 135, 84, 32
          {404} ford ranger, USA, 82, 4, 18.6, 120, 79, 28
          {405} chevy s-10, USA, 82, 4, 19.4, 119, 82, 31

* Combine the scan() and dimensions() operators to take a detailed look at the array's structure:

        >>> scan(dimensions(autos))
          {i} name, type, begin, end, chunk-size
        * {0} i, int64, 0, 406, 203

    Here you can see that the array has a single integer dimension "i", that the dimension encompasses the half-open range [0, 406), and that the dimension has been divided into "chunks", each with a maximum length of 203.

* Now, examine the array's attributes:

        >>> scan(attributes(autos))
          {i} name, type
        * {0} Model, string
          {1} Origin, string
          {2} Year, string
          {3} Cylinders, string
          {4} Acceleration, string
          {5} Displacement, string
          {6} Horsepower, string
          {7} MPG, string

   The array contains 8 attributes, each of which has a name and a type, all of which happen to be strings; in this case, because the source is a CSV file, which has no way to specify the types of its columns.

* Reload the CSV file, explicitly specifying the type of each column:

        >>> autos = load("../data/automobiles.csv", format="SSiidddd")
        >>> scan(attributes(autos))
          {i} name, type
        * {0} Model, string
          {1} Origin, string
          {2} Year, int32
          {3} Cylinders, int32
          {4} Acceleration, float64
          {5} Displacement, float64
          {6} Horsepower, float64
          {7} MPG, float64

    Note that each attribute now has a reasonable type for the underlying data.

* Compute summary statistics on the array, starting with a simple count of array elements, and specify an alternate output format for the scan() operator:

        >>> scan(aggregate(autos, "count"), format="kv")
        * {i} = {0}
            count_Model = 406
            count_Origin = 406
            count_Year = 406
            count_Cylinders = 406
            count_Acceleration = 406
            count_Displacement = 406
            count_Horsepower = 400
            count_MPG = 398

    Note that the "Horsepower" and "MPG" attributes have lower counts than expected ... this reflects not-a-number (NaN) values in the source file.

* Compute an average for each array attribute:

        >>> scan(aggregate(autos, "avg"), format="kv")
        * {i} = {0}
            avg_Model = --
            avg_Origin = --
            avg_Year = 75.921182266
            avg_Cylinders = 5.47536945813
            avg_Acceleration = 15.5197044335
            avg_Displacement = 194.77955665
            avg_Horsepower = 105.0825
            avg_MPG = 23.5145728643

    Note how the Horsepower and MPG attributes have returned valid average values that ignore the NaNs in the source data.  Also, note that the "Model" and "Origin" attributes have returned null values, since an average can't be computed on a string.

### Next Steps

* Although you only manipulated a small array in simple ways in the preceding examples, keep in mind that the array you were manipulating was *remote* ... stored only on the workers, not in your client.  Thus, you can use Slycat Analysis to work with huge arrays that wouldn't fit in memory on your client, and you can increase the number of workers to make the computation faster.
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

* When it starts, the slycat-analysis-coordinator.py creates a local worker for each CPU core on the host, a good default for today's hardware.  You can adjust this behavior by using the *--local-workers=n* command-line option to start *n* workers instead.  If you're running Slycat Analysis on a cluster, you could use *--local-workers=0* to run the coordinator by itself on a service node, then start workers manually on each compute node.