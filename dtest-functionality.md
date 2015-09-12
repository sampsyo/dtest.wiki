### API / Functionality

* Test if a single list/array resembles a known distribution
  * e.g. is this a powerlaw?

* Compare two distributions to see which is more like a known distribution
  * e.g. is this more like a powerlaw or a lognormal

* Support for multidimensional distributions
  * unclear how many open questions exist in this space... 
  * multivariate normal testing should be possible

* Test if distributions D1 and D2 are the same or far
  * return quantitative distance measures

* Hypothesis testing related functionality 
  * need to think this through more... 

* Summarize a suite of fuzz testing for future verification
  * record that you tested from normal, lognormal, uniform, etc
  * feed into a run time dtest framework for verifying performance 

* Ensemble algorithm selection
  * find out which algorithms work best for which distributions
  * automatically choose the best algorithm (or parameters) 