### Revolution Analytics R
The simplest way to introduce an (automatic) level of parallelism without any code change is to use the MKL libraries (Intel Math Kernel Library) within the freely available [Revolution Analytics R] (http://www.revolutionanalytics.com/). Not all calculational procedures will take advantage of the MKL, nevertheless the speed-ups are impressive.

**Code:**

**Links:**

[MKL blog] (http://blog.revolutionanalytics.com/2014/10/revolution-r-open-mkl.html) - Microbenchmark of the Pro R engine

[MKL bench] (https://github.com/ozzyjohnson/docker-rro) - Additional MKL Revo R benchmarks

[Revo R] (http://www.revolutionanalytics.com/revolution-revor-enterprise-benchmark-details) - Info about RevoR

[Pro R] (https://mran.revolutionanalytics.com/documents/rro/multithread/) - enefits of Multithreaded Performance with RRO
 
----
More to follow...