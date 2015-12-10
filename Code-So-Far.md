As of 12/7/2015:

- There's an implementation of many hash functions in `hash.cpp`. That program takes two arguments: a hash function ID and a filename containing numbers to hash. The filename should contain pairs of keys to try colliding. The program outputs the collision count.
- A driver script, `drive.py`, runs each hash function on each distribution. The hash functions are listed as configurations in `alternatives.json`, and the distributions are in `distributions.json`. It outputs a file called `results.json` containing scores for each pair in the cross product.
- A summarizer script, `winner.py`, picks the best hash function for each distribution. This is placed in `winner.json`. This uses `results.json`. You can run both scripts at once by typing `make winner.json`.
- A second driver script, `findclosest.py`, takes a data file and checks which distribution it resembles. Its arguments are the data filename and the distributions list (i.e., `distributions.json`). It prints the name of the closest distribution.
- Finally, an evaluation script called `eval.py` checks which hash function is *actually* best for a given data set. Its arguments are the configuration file (`alternatives.json`) and a data file.

The idea is that you should compare the ground-truth result from `eval.py` with the recommendation produced by a combination of `drive.py` and `findclosest.py`.

---

Next steps:

- (DONE! 12/9/15) A better hash function scoring metric. The current pairwise collision method is broken for real-world data files. 
- (DONE! 12/9/15) Add another level of automation that runs the entire toolchain and evaluates its performance.
- Output more data from closest vs winner comparison.
- Implement better distribution testers.
- Another data set / application.
- Investigate SMHasher and other related hash function testing.
- Abstract the interface so this works for more than just hash functions.
- Add robustness/sensitivity testing.
- Muse about an infinite alternative set (parameterized)
- Paper skeleton!