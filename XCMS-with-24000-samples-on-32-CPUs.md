## XCMS with 24,000 samples on 32 threads
The [xcms package] (https://bioconductor.org/packages/release/bioc/html/xcms.html) is used in life sciences for alignment of LC-MS and GC-MS datasets. XCMS is using the snow library under Windows and RMPI LINUX. The peak finding algorithm distributes the tasks to all available processors and then collects the data for final alignment.
````
 ### finds peaks in NetCDF, use number of slaves to distribute
    xset <- xcmsSet(nSlaves=myCPUs)
````
Subsequent xcms routines processes are not parallelized.    
