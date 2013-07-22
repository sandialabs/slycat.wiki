* sklearn.pls.cca normalizes its inputs by subtracting the mean and dividing by the standard deviation.
* vtkTrilinosCCA does the same thing.

* sklearn.pls.cca uses the "iterative NIPALS algorithm" as an alternative to using SVD, writing "It is similar to the Power method for determining the eigenvectors and eigenvalues of a X'Y."
* vtkTrilinosCCA uses lapack GESVD().


