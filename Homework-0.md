## Language Generation

* Download [non-case sensitive 2-grams](http://www.ngrams.info/download_coca.asp).
* Build a bigram model by measuring P(w<sub>i+1</sub>|w<sub>i</sub>) for each bigram.
* Given the first word being "dear", generate 10 sentences of length 20 where each bigram probability P(w<sub>i+1</sub>|w<sub>i</sub>) is greater than certain thresholds.
* Try out at least 5 different thresholds and compare the results.
* Write a report including your approach, results, and analysis.  Use the [ACL latex template](https://github.com/emory-courses/cs571/tree/master/latex/acl2017).

## Submission

* Compress your code and report into `hw0.zip` and submit it to: https://canvas.emory.edu/courses/29596/assignments/28821