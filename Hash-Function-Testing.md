### Hash testing state of the art
http://programmers.stackexchange.com/questions/49550/which-hashing-algorithm-is-best-for-uniqueness-and-speed

2014 Summer School:
http://www.diku.dk/summer-school-2014/
(we should at least be familiar with all of the material...)

### Relevant links to explore 
- New paper: http://arxiv.org/pdf/1411.7191v2.pdf This inspires the following direction for us.  In theory, you need certain independence assumptions (pairwise, four-wise, completely independent, etc) to get precise concentration bounds.  Certain hash functions (like OurHash) are pairwise independent, but apparently fail for applications that need more independence.  Other hash functions apparently behave in practice like they have more independence than they really do.  A potential application we could test, explicitly or implicitly, is the amount of independence exhibited by the hash function, on the current input distribution, and we can flag a warning if it is not independent enough, or automatically switch to a more heavy duty hash function. 

- Survey about all sorts of hashing things: http://arxiv.org/abs/1504.06804

### Milstead / Fremont on 9/12/15
* Create Generator class to be a wrapper around the C++ distributions.
* Added a piecewise_constant distribution that favors smaller numbers (in hash.cpp).  Also added poisson and uniform.
* Wrote a python script (runner.py) to sort the hash function rankings and print them as we sample more.
* Currently unclear about how to differentiate hash functions, but we have some solid leads about small range data vs large range.  We get consistent rankings of hash functions, detailed in output.txt
* Added water in the well to first steps file: we can have an automated test, summarize, check sequence.

### Solstice on 8/16/15 

* Currently, we have several hash functions, borrowed from that guy.  We can sample ints from a distribution D and calculate several measures, detailed in the next bullet point.

* We implemented
  * Sample x, y randomly from distribution Normal
  * Only keep samples between [0,1]
  * Check if hash(x) == hash(y)
  * Leads to Pr[hash(x) = hash(y)] estimate
  * We output Pr[hash(x) = hash(y)] * (# Buckets)
  * Should be = 1 for perfect hash function
  * Less than one is sampling error
  * Worst case is (# Buckets)

* For correctness, several measures may be useful.  
  * We can empirically estimate Pr[collision] by performing the following test many times:
    * Sample x, y randomly from distribution D
    * Check if hash(x) == hash (y)
  * Another performance test could be to measure the total excess bucket size:
    * Sample N numbers randomly from distribution D
    * Compare average bucket size to N/B.
    * Calculate "for each bucket: excess += size(bucket) - 1"
  * An even more robust test could be to calculate the distance between the uniform distribution and the actual histogram of bucket sizes.  If there are tons of buckets, we could use distribution testing.
    * This somewhat exemplifies the general framework of "test the input distribution and test the output distribution"

* For next steps: 
  * We want to determine which hash functions are appropriate for distribution D.  This could include hypothesis testing to more precisely calculate how well a hash function performs.  
  * We should use the distributions from C++ and we should provide a way for the use to make their own distribution (or feed in a file).
  * We also need to start thinking about the run time distribution testing aspects.