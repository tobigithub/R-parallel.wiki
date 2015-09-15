Simplified setups for the most common parallel packages are collected here. Many of the examples will work on OSX, Windows and LINUX. For the sake of laziness ***I focus mostly on Windows***. R has a decent history of messing up working code after [package updates] (http://stackoverflow.com/search?q=R+package+update+), and although many problems can be solved by experts the setup and use of old working scripts can be quite frustrating. All setups were performed on a fresh install of R 3.2.2 under Windows. Here we go.

### library (doParallel)
```R
### Installation of package with all dependent packages
chooseCRANmirror()
install.packages("doParallel", dependencies = c("Depends", "Imports")) 
# also installing the dependencies ‘foreach’, ‘iterators’
#package ‘foreach’ successfully unpacked and MD5 sums checked
#package ‘iterators’ successfully unpacked and MD5 sums checked
#package ‘doParallel’ successfully unpacked and MD5 sums checked

# load the doParallel for direct use
library(doParallel)
# make a cluster with all possible cores
cl <- makeCluster(detectCores())
# register the number of parallel workers (here all CPUs)
registerDoParallel(cl)
# return number of parallel workers
getDoParWorkers() 
# do some calculations, just an FFT example to keep CPU running
x = fft(rnorm(1E7))
# stop the cluster and remove  Rscript.exe childs (WIN)
stopCluster(cl)
```
Once this script is invoked for the first time the Windows firewall and all other personal firewalls will ask for permission.
![firewall-doparallel](https://cloud.githubusercontent.com/assets/2569565/9889785/08219386-5bb1-11e5-93ac-5fee5a563d79.png)

-----


### library (snow)
```R

```
-----

**Other packages:** doMC, doSMP, doSNOW, foreach

**Links:**

[R and reproducibility] (http://www.slideshare.net/RevolutionAnalytics/r-reproducibility) - some slides with ideas about running reproducible R code 