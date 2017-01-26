## Distributional Semantics

Your task is to apply a minimum spanning tree algorithm to cluster similar words together in vector space.

* Download the [word vectors](https://github.com/emory-courses/cs571/blob/master/homework/hw2/word_vectors.txt).
* Create a complete graph create by connecting all word vectors, where the distances between word pairs are measured by the cosine distance (1 - cosine similarity).
* Find a minimum spanning tree from the complete graph by running [Prim's algorithm](https://en.wikipedia.org/wiki/Prim%27s_algorithm).
* Install [Graphviz](http://www.graphviz.org).
* Save the minimum spanning tree as a `dot` file: [`sample.dot`](https://github.com/emory-courses/cs571/blob/master/homework/hw2/sample.dot).
* Find and implement a way of breaking the minimum spanning tree into meaningful clusters. Describe your approach and show the results in your report.

## Input Format

Each line in the [input file](https://github.com/emory-courses/cs571/blob/master/homework/hw2/word_vectors.txt) consists of a word and its vector representation.  For instance, the first line consists of the word "New" (0th column) and its vector representation (1st - 50th columns).

## Submission

* Compress your code and report into `hw2.zip` and submit it to: https://canvas.emory.edu/courses/29596/assignments/31890