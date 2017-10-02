The world of parallel R packages is wonderfully cluttered and is based on OS divergence (Linux, Mac, Win) plus the history of clusters, grids and now clouds. The reason that many parallel code snippets do not work out of the box (see R parallel issues on [stackexchange.com](www.stackexchange.com) and [stackoverflow.com](www.stackoverflow.com)) and endless discussions about simple parallel code is what the end-user gets. 

![6959548877_9a5b8e1b0f_m](https://cloud.githubusercontent.com/assets/2569565/9974650/039f89c6-5e4f-11e5-973c-a03b68f3f14e.jpg)

Photo: [Tony Hisgett@Flickr](https://www.flickr.com/photos/hisgett/6959548877)


I understand that parallel packages that support large clusters have other requirements such as complex schedulers than those for simple multi CPU workstations and therefore I can offer no remedy, just some simple guidance in tables and text. There are also some OpenCL and CUDA packages, few have Windows support, the list below is a compilation of the most commonly used R packages.

| Num | R parallel package  | WIN | LINUX | MAC | Information | GitHub LOC
|-----|--------------------|-----|-------|-----|-----------------|-------|
| 1   | [doParallel](https://cran.r-project.org/web/packages/doParallel/index.html)         | Y   | Y     | Y   | merger of doSNOW and doMC      |[7,861](https://github.com/search?l=r&q=%22library%28doParallel%29%22&ref=searchresults&type=Code&utf8=%E2%9C%93) |
| 2   | [parallel](http://stat.ethz.ch/R-manual/R-devel/library/parallel/html/00Index.html)           | Y       | Y         | Y       | In R core (not CRAN), merger of snow and multicore   |[12,473](https://github.com/search?l=r&q=%22library%28parallel%29%22&ref=searchresults&type=Code&utf8=%E2%9C%93) |
| 3   | [snowfall](https://cran.r-project.org/web/packages/snowfall/index.html)           | Y       | Y         | Y       | wrapper for snow |[935](https://github.com/search?l=r&q=%22library%28snowfall%29%22&ref=searchresults&type=Code&utf8=%E2%9C%93) |
| 4   | [snow](https://cran.r-project.org/web/packages/snow/index.html)               | Y     | Y      | Y    |Network of Workstations |[1,680](https://github.com/search?l=r&q=%22library%28snow%29%22&ref=searchresults&type=Code&utf8=%E2%9C%93) |
| 5   | [doSNOW](https://cran.r-project.org/web/packages/doSNOW/index.html)             | Y   | Y     | Y   | Foreach parallel for snow |[1,360](https://github.com/search?l=r&q=%22library%28doSNOW%29%22&ref=searchresults&type=Code&utf8=%E2%9C%93) |
| 6   | [doMC](https://cran.r-project.org/web/packages/doMC/index.html)               | N   | Y     | Y   | better use doParallel|[5,346](https://github.com/search?l=r&q=%22library%28doMC%29%22&ref=searchresults&type=Code&utf8=%E2%9C%93) |
| 7   | [Rmpi](https://cran.r-project.org/web/packages/Rmpi/index.html)               | Y     | Y       | Y     | Message Passing Interface for R|[783](https://github.com/search?l=r&q=%22library%28Rmpi%29%22&ref=searchresults&type=Code&utf8=%E2%9C%93) |
| 8   | [doMPI](https://cran.r-project.org/web/packages/doMPI/index.html)              | N     | Y        | Y      | Foreach parallel for Rmpi|[281](https://github.com/search?l=r&q=%22library%28doMPI%29%22&ref=searchresults&type=Code&utf8=%E2%9C%93) |
| 9  | [doRNG](https://cran.r-project.org/web/packages/doRNG/index.html)             | Y     | Y       | Y     | parallel foreach loops|[267](https://github.com/search?l=r&q=%22library%28doRNG%29%22&ref=searchresults&type=Code&utf8=%E2%9C%93) |
| 11  | [Rth](https://github.com/Rth-org/Rth)               | -   | Y     | Y   | allows CUDA and OpenMP |[18](https://github.com/search?l=r&q=%22library%28Rth%29%22&ref=searchresults&type=Code&utf8=%E2%9C%93)|
| 12  | [future](https://cran.r-project.org/web/packages/future/index.html)             | Y   | Y     | Y   | parallel expressions | [179](https://github.com/search?l=R&q=%22library%28future%29%22&type=Code&utf8=%E2%9C%93) |
| 13  | rvpm               | -   | -     | -   | removed from CRAN (do not use) |
| 14  | multicore          | -   | -     | -   | removed from CRAN (do not use) |

**Which library to use for Windows?** I think the R core library(parallel) and the library(doParallel), library(doSNOW) were the least painful to install and almost worked out of the box. 

**Which libraries not to use for Windows?** I think all the code that requires the unsupported libraries (rvpm or multicore) should not be used. Examples maybe ported. Also doMC is not supported under Windows and library(Rmpi) requires the installation of OpenMPI or MPICH. Both  OpenMPI or MPICH work fine under Windows, but once R gets involved the library settings, DLL calls and other setups will not work out of the box. 

**Which parallel libraries to use for OSX and LINUX?** I think library(parallel) and those with the most examples or lines of code (LOC), see table  above, because that could provide some good examples. 

---

**Links**:


* [A Survey of R Software for Parallel Computing](http://pubs.sciepub.com/ajams/2/4/9/) - Esam Mahdi

* [CRAN Parallel package overview](https://cran.r-project.org/web/views/HighPerformanceComputing.html) - High Performance Computing with R

* [Difference or parallel packages](http://stackoverflow.com/questions/28989855/the-difference-between-domc-and-doparallel-in-r) explains some heritage of R parallel packages