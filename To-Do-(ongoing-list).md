## May 29 

1. Pre-paper planning and tasks.  Goal: LSH case study and background and vision.
  1. Explain that real applications have a variety of interesting, statistical scoring possibilities
  2. LSH Case study
    - synthetic data sets
    - justify score function (num_probes + bucket size?)
    - p-value for multivariate data
    - difference in best parameters for the real world datasets
    - performance score, too
  3. Briefly describe future case studies (ML, Image Filters, Parallel Similarity Search, ...)
  4. Related work 
      - Nitro and follow-up, 
      - Hadi's paper, 
      - fuzz testing
  5. Distribution testing theory literature
    - equivalence testing.
    - ks_2samp test
    - uniformity testing
  6. dTest Framework details
    - wrapper around a program
    - statistical tests at runtime, for the input, and for guarantees
    - extensible test and distribution generation
    - configuration file
    - how to run dTest
    - how to interpret the output / results 

2. Writing! Task list.
  - [ ] Brain dumping for LSH stuff.  Leave blanks for future science. [C]
  - [ ] Describe the dTest system, as it works currently. [A]
    - [x] overview
    - [ ] usage stuff (in the appendix at the end)
      - [ ] examples (command line)
      - [ ] intermediate files
      - [ ] writing an extensible distribution or test
    - [ ] future features
  - [x] Picture drafts [A]
    - Fix that damn picture (about the overall system), with section numbers.
  - [ ] Describe the ks_2samp and Clopson-Pearsonson, briefly. [AC]
  - [ ] Gather some references and add short blurbs about them. [AC]
    - Nitro
    - Petabricks
    - Hadi's paper
    - Hash testing paper
    - Review some current parameter choosing strategies for LSH
  - [ ] Make a pass over the intro [C]
  - [ ] Propose evaluation methodology, hypothetically [AC]
    - generate a fake plot or two
  - [x] Collapse the applications into a single, coherent section. [AC]
    - brain dump some more details about them
    - transcribe our email conversation about the ML application [C]

### Adrian: Describe the dTest system, Update that damn picture 
### Cyrus: Brain dump LSH, Pass over the intro, and ML Application

2. The previous todo list is still relevant for bigger tasks.

## April 1

1. Finish pushing the initial version of LSH through the dtest framework.
  1. Support extensible distribution tests (just like we now have extensible distribution *generators*).
  2. Write appropriate distribution tests for the LSH application.
  3. Run it (`python -m dtest lsh-examples`) and see how it goes.
  4. Add more distribution choices to the application.
  5. Think more about the right "score" function for the approx-KNN/LSH application.
2. Finish the chunking and shuffling business for the distance application.
3. Paper: add specific description of each application's quality metric. Add a section that describes, generically, how applications should specify this.
4. Generate useful plots for the three applications we have so far that are worth including in the paper.
  1. Figure out how to generate a plot that compares a given dtest-ified application with "the best static configuration."
5. Add useful logging to the `dtest` program.
6. Add the Robert Grosse ML Model selections stuff.
  1. Add it as a submodule, if that's the right thing to do https://github.com/rgrosse/compositional_structure_search
  2. Explore its viability as a case study / app.

## February 20 

1 gather locality-sensitive hashing algorithms
  - FALCONN https://pypi.python.org/pypi/FALCONN
  - Covering LSH http://arxiv.org/abs/1507.03225 / http://arxiv.org/pdf/1602.02620.pdf
  - FLANN http://www.cs.ubc.ca/research/flann/
  - E2LSH http://www.mit.edu/~andoni/LSH/manual.pdf
  - OptimalLSH https://github.com/yahoo/Optimal-LSH

2 continue writing in sections
  - details for approximation and accuracy (apps 3 and 4)

3 look into smasher
  - https://github.com/aappleby/smhasher

4 formulate exactly what experiment we want for the similarity application
  -  need to (1) motivate our quality measure, and (2) distinguish among hash alternatives

5 gather more distribution tests from the literature
  - http://www.wisdom.weizmann.ac.il/~oded/PDF/pt-dist.pdf
  - http://arxiv.org/abs/1601.05557
  - http://www.cs.columbia.edu/~ccanonne/files/papers/2015-testingkhistograms.pdf
  - http://www.cs.columbia.edu/~ccanonne/files/misc/2015-survey-distributions.pdf


## Fremont Day TODO List
* Add more distributions
* Investigate uniform/poisson weirdness
* Score then choose the best (finding tests for the same dists)

* Water in the well
  * Step 1: test function, rank each hash, write to file the tests and params
  * Step 2: runtime checker classifies the new dist against output file, chooses a hash function, produces a runtime warning if no best match.
  * We already have, in the check dir, some semblance of the ks2test.

### Previous Days 
* OpenCV  
  * Previous Goal: Install OpenCV and get a few of the edge-detection filters running on example images. Run some images through them and compare the outputs.
  * This got postponed a bit while we look at Hash functions and potentially other applications with a more clear vision.  
  * Running approximations for image processing does seem like it will be a solid "test if the approximation will work" scenario. 

* Distribution testing:
1. Implement (or steal implementations of) some interesting distribution tests.
  * [Kolmogorov-Smirnov](https://en.wikipedia.org/wiki/Kolmogorov–Smirnov_test)
    * [Kuiper](https://en.wikipedia.org/wiki/Kuiper%27s_test)
  * [Anderson-Darling](https://en.wikipedia.org/wiki/Anderson–Darling_test): [Julia](https://github.com/manuamador/AD_StatTest-julia)
  * extended k-sample Anderson-Darling: [R kSamples](https://cran.r-project.org/web/packages/kSamples/index.html)
     * Two-dimensional kolmogorov-smirnov discussion via stack exchange 
          (http://stats.stackexchange.com/questions/25946/goodness-of-fit-for-2d-histograms)
2. Theory paper links
  * Clement Canonne's Distribution Testing Survey
         (http://eccc.hpi-web.de/report/2015/063/)
  * Recent blog post with some more results: https://mittheory.wordpress.com/2015/08/09/distribution-testing-do-it-with-class/
3. Generate some samples form known-similar distributions and run these test on them; similarly for known-different distributions. Check that they actually give the right answers.

* Collect some hash functions whose uniformity we can compare.
  * We made some progress on this last time.
  * We should start working on thinking through some formal testing criteria. 

For the system implementation:

- Gather examples. For each example, we need:
    - An algorithm.
    - Distributions of inputs.
    - A set of distribution tests for the input.
    - Desired properties for the output distributions.
- An input *generator* for the application's inputs.
- A run-time checker that implements the distribution test on the input distribution.

For the "paper":

- Theory about the guarantees for fuzz testing.
- Experiments:
    - How often we correctly catch bad distributions (i.e., showing our guarantees empirically).
    - The overhead (cost) of run-time checking.