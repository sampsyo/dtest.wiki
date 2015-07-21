* Parallel Triangle Counting in Large Real World Graphs
  - There is a growing body of literature on why triangle algorithms work well on real world graphs.
  - This paper uses a model for generating random "real world graphs" (http://arxiv.org/pdf/1407.1116v1.pdf)
  - One salient point is that the degree distribution of the graph heavily influences the total runtime.
  - Since I've been working on parallel algorithm things, I would love to extend our framework. 
  - Hash tables and other load balancing seem like something we need to tackle first though.
  
* Hash Tables
  - This blog post (and other posts on the blog) do some testing of real world hash functions and how well they work for different application areas (http://research.neustar.biz/2012/08/20/k-minimum-values-sketching-error-hash-functions-and-you/).
  - I haven't read it thoroughly, but it seems like it could have some good things for us to recreate.

* Image Filters