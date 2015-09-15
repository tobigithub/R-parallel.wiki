Simplified setups for the most common parallel packages are collected here. Many of the examples will work on OSX, Windows and LINUX. For the sake of laziness ***I focus mostly on Windows***. R has a decent history of messing up working code after [package updates] (http://stackoverflow.com/search?q=R+package+update+), and although many problems can be solved by experts the setup and use of old working scripts can be quite frustrating. All setups were performed on a fresh install of R 3.2.2 under Windows. Here we go.

### library (doParallel)
```R
### Installation of package with all dependent packages
install.packages("doParallel", dependencies = c("Depends", "Imports")) 
```
-----


### library (snow)
```R

```
-----

**Other packages:** doMC, doSMP, doSNOW, foreach

**Links:**

[R and reproducibility] (http://www.slideshare.net/RevolutionAnalytics/r-reproducibility) - some slides with ideas about running reproducible R code 