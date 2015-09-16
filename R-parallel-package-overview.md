The world of parallel R packages is wonderfully cluttered and I think based on the OS divergence (Linux, Mac, Win) plus the history of clusters, grids and now clouds. The reason that many parallel code snippets do not work out of the box (see R parallel issues on [stackexchange.com] (www.stackexchange.com) and [stackoverflow.com] (www.stackoverflow.com)) and endless discussions about simple parallel code is what we get. 

I understand that packages that support running code on large clusters need other requirements than those for simple multi CPU workstations and therefore I can offer no remedy, just some simple guidance in tables and text.

| Num | Package  | WIN | LINUX | MAC | Information                    |
|-----|--------------------|-----|-------|-----|--------------------------------|
| 1   | [doParallel](https://cran.r-project.org/web/packages/doParallel/index.html)         | Y   | Y     | Y   | merger of doSNOW and doMC      |
| 2   | [parallel](http://stat.ethz.ch/R-manual/R-devel/library/parallel/html/00Index.html)           |     |       |     | In R core (not CRAN), merger of snow and multicore   |
| 3   | [snowfall](https://cran.r-project.org/web/packages/snowfall/index.html)           |     |       |     | wrapper for snow               |
| 4   | [snow](https://cran.r-project.org/web/packages/snow/index.html)               |     |       |     |                                |
| 5   | [doSNOW](https://cran.r-project.org/web/packages/doSNOW/index.html)             | Y   | Y     | Y   |                                |
| 6   | [doMC](https://cran.r-project.org/web/packages/doMC/index.html)               | N   | Y     | Y   | use doParallel                 |
| 7   | [snowfall](https://cran.r-project.org/web/packages/snowfall/index.html)           |     |       |     |                                |
| 8   | [Rmpi](https://cran.r-project.org/web/packages/Rmpi/index.html)               |     |       |     |                                |
| 9   | [doMPI](https://cran.r-project.org/web/packages/doMPI/index.html)              | N     | Y        | Y      |                                |
| 10  | [doRNG](https://cran.r-project.org/web/packages/doRNG/index.html)             |     |       |     | parallel foreach loops         |
| 11  | rvpm               | -   | -     | -   | removed from CRAN (do not use) |
| 12  | multicore          | -   | -     | -   | removed from CRAN (do not use) |


---

**Links**:


* [A Survey of R Software for Parallel Computing] (http://pubs.sciepub.com/ajams/2/4/9/) - Esam Mahdi

* [CRAN Parallel package overview] (https://cran.r-project.org/web/views/HighPerformanceComputing.html) - High Performance Computing with R

* [Difference or parallel packages] (http://stackoverflow.com/questions/28989855/the-difference-between-domc-and-doparallel-in-r) explains some heritage of R parallel packages