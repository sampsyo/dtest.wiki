###

PLSH Paper
http://istc-bigdata.org/plsh/docs/plsh_paper.pdf
*Section 7.3* explains their parameter selection method

FALCONN github
https://github.com/falconn-lib/falconn/wiki
and paper
http://arxiv.org/abs/1509.02897

CoveringLSH
http://arxiv.org/abs/1507.03225 (theory)
http://arxiv.org/abs/1602.02620 (empirical implementation)

(Laarhoven paper with covering code thing http://arxiv.org/pdf/1511.07527.pdf)

Multi-index hashing 
"Fast exact search in Hamming space with multi-index hashing."
https://www.cs.toronto.edu/~norouzi/research/papers/multi_index_hashing.pdf
code: http://www.cs.toronto.edu/~norouzi/research/mih/

Parameter-free range reporting
Thomas D. Ahle, Martin Aumüller, and Rasmus Pagh
http://arxiv.org/pdf/1605.02673.pdf

### Hash Tables
  - new and possibly useful theory paper http://arxiv.org/abs/1411.7191 on better hash function stuff and approximation algorithms and this one http://arxiv.org/abs/1411.4982
  - This blog post (and other posts on the blog) do some testing of real world hash functions and how well they work for different application areas (http://research.neustar.biz/2012/08/20/k-minimum-values-sketching-error-hash-functions-and-you/).
  - What about LSH?  Does this give a different quality metric?

### Sketching 
* Count min sketch uses lots of hash functions
http://web.stanford.edu/class/cs168/l/l2.pdf
* Deterministic heavy hitter algorithm that does much better when the input data is zipfian
https://icmi.cs.ucsb.edu/research/tech_reports/reports/2005-23.pdf

### Image Filters

### Molecular Dynamics Simulations
  * The project page: https://dakota.sandia.gov
  * The hope is that they have some great stuff to build on about providing guarantees (both mathematically and implementationally) for testing.
  * I bet their area also has an analogue to fuzz testing.

### Massive Graph Analytics
  * As for another possible use case, I've been trying to tie together our investigations and some of the big data graph algorithm stuff I've been thinking about.
  * Nice package: https://networkit.iti.kit.edu .  
  * They have a concise, informative overview video, and it contains three things I thought were totally relevant:
    * powerlaw, a python module for testing for powerlaw distributions https://pypi.python.org/pypi/powerlaw
    * networkit's wealth of random graph generation possibilities 
    * the approximation algorithms they mention, for example for clustering coefficients (it would be cool if we could do input testing and then switch to run an approximation instead of an exact algorithm if we think it will be fine... or to do input testing to send a warning if an approximation might be bad!)

### Parallel Triangle Counting in Large Real World Graphs 
  - This is sort of a subarea of the above... but maybe interesting in its own right.
  - There is a growing body of literature on why triangle algorithms work well on real world graphs.
  - This paper uses a model for generating random "real world graphs" (http://arxiv.org/pdf/1407.1116v1.pdf)
  - One salient point is that the degree distribution of the graph heavily influences the total runtime.
  - Since I've been working on parallel algorithm things, I would love to extend our framework. 
  - Hash tables and other load balancing seem like something we need to tackle first though.
 
### Financial/Portfolio stress testing:
  * If you have a financial portfolio, with many financial things, each can make money or lose money, and so you want to assess which things are doing well on the current input distributions and which things are risky.
  * This seems to be a classic area in stats thats being revived a bit by data scientists.
  * Here's a somewhat disappointing video with some high level observations: https://www.youtube.com/watch?v=_0HPHhkFwg0
  * I like her points about differentiating the "designer" and "evaluator", where the designer has intentions for each thing, and the evaluator wants to somewhat externally tell you which will do well and which may fail. 
  * Also, she hints at techniques where instead of looking at all the 2^n tests for n things, you impose some independence assumptions, and test things somewhat separately.
  * She references this paper by Lattimore and Hutter and it looks a little too optimistic but it does have lots of references:  http://arxiv.org/pdf/1111.3846v1.pdf
  * Anyway, I guess the hope is that we can use the dtest framework for shed some light on this almost social science domain.  I think that would be super cool.  And get us on reddit or something.  #hoopdreamsfornerds

### Worthiness of expensive computations.
  * Luis had an idea for a project that could be a killer application for us.  
  * Can we test whether it's a good idea to rerun the same set of computations on an updated data set?  
  * I'm imagining a scenario where a company or research group runs an energy and time intensive computation, and after doing so, some time passes, and their data has changed slightly.  Is it worth it to rerun the computation or will doing so likely lead to the same results. 
  * Distribution testing seems to fit well with this task in a couple of ways:
    * If we could quickly score the new data, then we could help inform the decision whether to rerun the computation. 
    * If the output was itself a distribution, then maybe we could say something about the output distribution for the old data vs the new data.  
   * Overall, it's like a "noisy diff" but with more focus on fine-grained properties of the distribution. 
* One easy direction:  consider a distributed setting and do local checks if we should redo the global hash function. 