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


