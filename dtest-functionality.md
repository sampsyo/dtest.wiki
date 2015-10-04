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

### Large number of samples paradox! 
Stackexchange post about testing normality when you have a large number of samples.  The discussion is comparing two ideas of close to normal.  The first is a small amount of noise in a real life data set, that is normal for some practical purposes.  The second is generating samples from an actual normal and how you when you get more samples, it should look more normal (as opposed to more possibly noisy).  This will be something we need to formalize and fix.  I think the notion of looking at distances between distributions, such as the total variation distance, and letting this vary appropriately based on sample size, is a great way to go (this is what the theory people do).
http://stats.stackexchange.com/questions/2492/is-normality-testing-essentially-useless
Many of the comments have interesting content and references. 

Some other links: 
http://stackoverflow.com/questions/23251759/how-to-determine-what-is-the-probability-distribution-function-from-a-numpy-arra
Also an interesting article they mention about comparing some social science studies 
http://isites.harvard.edu/fs/docs/icb.topic988008.files/micceri89.pdf

