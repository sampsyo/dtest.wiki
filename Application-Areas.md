 
* Hash Tables
  - This blog post (and other posts on the blog) do some testing of real world hash functions and how well they work for different application areas (http://research.neustar.biz/2012/08/20/k-minimum-values-sketching-error-hash-functions-and-you/).
  - I haven't read it thoroughly, but it seems like it could have some good things for us to recreate.

* Image Filters


* Molecular Dynamics Simulations
  * The project page: https://dakota.sandia.gov
  * The hope is that they have some great stuff to build on about providing guarantees (both mathematically and implementationally) for testing.
  * I bet their area also has an analogue to fuzz testing.

* Massive Graph Analytics
  * As for another possible use case, I've been trying to tie together our investigations and some of the big data graph algorithm stuff I've been thinking about.
  * Here's a 30 min video about a python/c++ package called networkit that we might find very useful as well
https://networkit.iti.kit.edu .  
  * Three things I thought were totally relevant are
    * powerlaw, a python module for testing for powerlaw distributions https://pypi.python.org/pypi/powerlaw
    * networkit's wealth of random graph generation possibilities 
    * the approximation algorithms they mention, for example for clustering coefficients (it would be cool if we could do input testing and then switch to run an approximation instead of an exact algorithm if we think it will be fine... or to do input testing to send a warning if an approximation might be bad!)

* Parallel Triangle Counting in Large Real World Graphs 
  - This is sort of a subarea of the above... but maybe interesting in its own right.
  - There is a growing body of literature on why triangle algorithms work well on real world graphs.
  - This paper uses a model for generating random "real world graphs" (http://arxiv.org/pdf/1407.1116v1.pdf)
  - One salient point is that the degree distribution of the graph heavily influences the total runtime.
  - Since I've been working on parallel algorithm things, I would love to extend our framework. 
  - Hash tables and other load balancing seem like something we need to tackle first though.
 