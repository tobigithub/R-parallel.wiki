## XCMS with 24,000 samples on 32 threads

The [xcms package] (https://bioconductor.org/packages/release/bioc/html/xcms.html) is used in life sciences for alignment of LC-MS and GC-MS datasets. XCMS is using the snow library under Windows and RMPI LINUX. The peak finding algorithm distributes the tasks to all available processors and then collects the data for final alignment.

![](https://cloud.githubusercontent.com/assets/2569565/9664762/cae69078-5220-11e5-9fe4-674b76b06258.PNG)

````
 ### finds peaks in NetCDF, use number of slaves to distribute
    xset <- xcmsSet(nSlaves=myCPUs)
````
Subsequent xcms routines processes are not parallelized. **Memory requirement** is 120 MByte per thread, so for 32 threads around 4 Gbyte which is very convenient for small datafiles, however larger files will require more. The processing speed is around

````
user   	  system  elapsed [s]
25672.34  2135.20 31232.23 
````

---