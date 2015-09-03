This is a loose collection of errors thrown from multiple R packages and potential solutions

### RMPI
````
Error in mpi.comm.spawn(slave = mpitask, slavearg = args, nslaves = count,  : 
  Other MPI error, error stack:
MPI_Comm_spawn(cmd="C:/RRO/R-3.2.1/bin/Rscript.exe", argv=0x0000000006DE2088, maxprocs=3, MPI_INFO_NULL, root=0, MPI_COMM_SELF, intercomm=0x000000001149C2F0, errors=0x0000000012067D68) failed
Function not implemented
````
**Solution:** None, RMPI function not implemented for Windows. See [RMPI code] (https://github.com/cran/Rmpi/blob/master/R/Rparutilities.R)

In special case of xcms, uninstall Rmpi and snow will be used.

---

