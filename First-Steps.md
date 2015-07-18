* Install OpenCV and get a few of the edge-detection filters running on example images. Run some images through them and compare the outputs.
* Distribution testing:
    1. Implement (or steal implementations of) some interesting distribution tests.
        * [Kolmogorov-Smirnov](https://en.wikipedia.org/wiki/Kolmogorov–Smirnov_test)
        * [Anderson-Darling](https://en.wikipedia.org/wiki/Anderson–Darling_test): [Julia](https://github.com/manuamador/AD_StatTest-julia)
        * extended k-sample Anderson-Darling: [R kSamples](https://cran.r-project.org/web/packages/kSamples/index.html)
    2. Generate some samples form known-similar distributions and run these test on them; similarly for known-different distributions. Check that they actually give the right answers.
* Collect some hash functions whose uniformity we can compare.