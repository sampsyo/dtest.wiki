# Project / Paper Optimistic Outcomes
# Algorithm Drafting and Distribution Testing

## Winter Abstract / Outline
**Punchline:** Distribution testing can be a low effort way to choose the best algorithm.

Contributions

1. Workflow to make distribution testing practical.
1. Distribution testing solves the problem of X in domain Y.
1. Distribution testing conceptually simplifies and helps define the problem space of unpredictable data and unspecific quality.

Problem
- Enforcing statistical quality properties
- Formalizing fuzz testing
- Choosing the best algorithm or parameter set
- Applications with more deterministic quality.  These have good type checking and correctness testing.  Other application with aggregate/statistical quality.  The latter is getting more important and is underserved.   
- Identifying a category of problems, solved in different ways in different domains (OS scheduling, load balancing, repeated small computationally).  In scientific computing, there might be an actual distribution and different algorithms actually depend on this.  Identify the common thread.  
- We found four domain case studies.  We can outperform them on the key metric over the best static parameter setting.  We can measure either over time on a long data set or over many different data sets.  
- If we do actually solve problem of running the right algorithm when we have unpredictable input, we can put this right up front.  For example, for LSH we can do better than any single algorithm, when run on many data sets. 


## Summer Abstract
1. We develop a suite of algorithms to test properties of the input distribution to a user-written application.  Our tests occur at run time, come with with formal guarantees, and incur minimal overhead.  We can also test output distributions for functions that generate multiple outputs. Combined input/output distribution testing generalizes black-box program verification.  To maximize efficiency and practicality, we employ approximation algorithms recently developed in the theoretical computer science community for discrete distribution testing.

2. We accompany our suite of distribution testing algorithms with a formal analysis for many common use cases. For example, we introduce a formal model for fuzz testing and derive asymptotic guarantees.  One use case is the following. A user will test their application on collection of possible input distributions.  Afterward, we can give run-time derived guarantees and information about how well the current input distribution resembles the test distributions.  Moreover, we derive our guarantees from explicit error bounds for some common situations.

3. As an application of formal fuzz testing, we consider the task of choosing a good hash function.  We empirically verify that our run-time distribution testing framework leads to better load balancing and only incurs a small overhead in time.

4.  As another application, we look at approximation algorithms (for images, or graphs, or noisy diffs, or machine learning, or finance).  In this scenario, the algorithm already trades accuracy for efficiency.  For algorithms where the accuracy depends on the input distributions, we provide a dynamic, run-time ensemble approach to producing more accurate solutions by choosing the appropriate algorithms.  When only a single algorithm exists for a task, we provide a confidence score. 

5.  As a final application, we consider the question of automatically determining the value in rerunning an expensive computation on slightly modified data. This task fits well into the distribution testing framework.  More precisely, our algorithms provide confidence guarantees that accurately predict how different the output will be on the new data compared with the old. 

### Data Predictability
Another way to phrase why dtest will work is that there are many data sets / types / patterns with lots of predictability.  Some data are not predictable at all.  But certain data, although they change frequently, may have very similar properties.  For example, data coming from sensors or social media or simulations might be updated regularly, but have consistency.  This is different from (i) static data, and (ii) changing data with no predictability. 

### Large number of samples paradox! 
Stackexchange post about testing normality when you have a large number of samples.  The discussion is comparing two ideas of close to normal.  The first is a small amount of noise in a real life data set, that is normal for some practical purposes.  The second is generating samples from an actual normal and how you when you get more samples, it should look more normal (as opposed to more possibly noisy).  This will be something we need to formalize and fix.  I think the notion of looking at distances between distributions, such as the total variation distance, and letting this vary appropriately based on sample size, is a great way to go (this is what the theory people do).
http://stats.stackexchange.com/questions/2492/is-normality-testing-essentially-useless
Many of the comments have interesting content and references. 

Some other links: 
http://stackoverflow.com/questions/23251759/how-to-determine-what-is-the-probability-distribution-function-from-a-numpy-arra
Also an interesting article they mention about comparing some social science studies 
http://isites.harvard.edu/fs/docs/icb.topic988008.files/micceri89.pdf