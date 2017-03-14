## Sentiment Analysis

Your task is to develop a statistical model that takes a document and classifies it into one of the 5 sentiments: 0 - very negative, 1 - negative, 2 - neutral, 3 - positive, 4 - very positive.

* Download the following files: [`sst.trn.tsv`](https://github.com/emory-courses/cs571/blob/master/homework/hw3/sst.trn.tsv), [`sst.dev.tsv`](https://github.com/emory-courses/cs571/blob/master/homework/hw3/sst.dev.tsv), [`sst.tst.tsv`](https://github.com/emory-courses/cs571/blob/master/homework/hw3/sst.tst.tsv).
* Each line in the file represents a document, where the format is as follows:

   ```
  line ::= <label><tab><document>
  document ::= <token>(<space><token>)*
   ```

* Convert each document into a vector with your favorite method.
* Implement the [perceptron](https://en.wikipedia.org/wiki/Perceptron) and train statistical models using different learning rates. Use the [training set](https://github.com/emory-courses/cs571/blob/master/homework/hw3/sst.trn.tsv) for training and the [development set](https://github.com/emory-courses/cs571/blob/master/homework/hw3/sst.dev.tsv) for validation.
* Run the most optimized model on the [evaluation set](https://github.com/emory-courses/cs571/blob/master/homework/hw3/sst.tst.tsv) and print the predicted output.  Save the output to `hw3.out` where each line represents the predicted label for each document.
* Improve your model using different learning algorithms or lexicons if you can. Every submission will be ranked and the ranking score will be reflected to your grade.
* Write a report describing your approach, results, and analysis.  Use the [ACL latex template](https://github.com/emory-courses/cs571/tree/master/latex/).

## Submission

* Compress your code and report into `hw3.zip` and submit it to: https://canvas.emory.edu/courses/29596/assignments/32552