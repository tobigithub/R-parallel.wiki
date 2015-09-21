This page features a loose collection of parallel R code that works (# run). However I am currently not using [Rocker](https://github.com/rocker-org/rocker) so R example code may fail at any momement with any update or package upgrade. All examples were deployed under PRO 3.2.2 under Windows7 with a clean installations. 

### Create 120 node doSNOW cluster
This example creates a doSNOW cluster with 120 nodes and plots a Gantt chart. IT will work on any computer. Under Windows each rscript client require 44 Mb memory (120*44=5,280 Mbyte), hence 6 GByte RAM is needed. Execute the following code and you shall be rewarded with the pretty picture below. For lesser memory machines try the example with 64 nodes. R source code is linked below.

````R
# Run the doSNOW 120 node cluster demo (copy/paste into R)
source(url("https://raw.githubusercontent.com/tobigithub/R-parallel/gh-pages/R/code-snippets/create-120node-doSNOW-cluster.R"))
# Total time: 10 seconds 
````

![dosnow-120-nodes-cluster](https://cloud.githubusercontent.com/assets/2569565/9982138/b34c3cf6-5f86-11e5-9ab4-f201f91b9610.PNG)

The figure above shows on the x-axis the time spent for calclations (in seconds) and on the y-axis the number of deployed nodes. A very lovely figure indeed.

**Source code**: 

* [create-120node-doSNOW-cluster.R](https://github.com/tobigithub/R-parallel/blob/gh-pages/R/code-snippets/create-120node-doSNOW-cluster.R) 

* [create-64node-doSNOW-cluster.R](https://github.com/tobigithub/R-parallel/blob/gh-pages/R/code-snippets/create-64node-doSNOW-cluster.R)

----

More to come...