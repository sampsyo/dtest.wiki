### API / Functionality

(1) Test if a single list/array resembles a known distribution
  * e.g. is this a powerlaw?

(2) Compare two distributions to see which is more like a known distribution
  * e.g. is this more like a powerlaw or a lognormal

(3) Support for multidimensional distributions
  * unclear how many open questions exist in this space... 
  * multivariate normal testing should be possible

(4) Test if distributions D1 and D2 are the same or far
  * return quantitative distance measures

(5) Hypothesis testing related functionality 
  * need to think this through more... 

(6) Summarize a suite of fuzz testing for future verification
  * record that you tested from normal, lognormal, uniform, etc
  * feed into a run time dtest framework for verifying performance 

(7) Ensemble algorithm selection
  * find out which algorithms work best for which distributions
  * automatically choose the best algorithm (or parameters) 

### Testing our algorithms.
I've been looking into some of the theory literature and there are many cool results for testing different type of distributions.  However some of the algorithms are quite hairy and I imagine we will want to make some practical simplifications.  To justify doing so, we might need to do some testing of our own, to see which simplifications seem to retain vs negate the theory results.  We need to thing about some tests to test dtest!


