## Named Entity Recognition

Your task is to develop a named entity recognizer that takes a sentence and recognizes each named entity using the BILOU notation:

* Download the [CoNLL'03 shared task dataset](../tree/master/benchmarks/named-entity-recognition).
* Develop a model by converting features into sparse vectors.
* Develop another model by converting features into dense vectors using word embeddings (e.g., [google news](https://drive.google.com/file/d/0B7XkCwpI5KDYNlNUTTlSS21pQmM)).
* Optimize your models using different features and optimizers.
* Run the most optimized models on the [evaluation set](../tree/master/benchmarks/named-entity-recognition/conll03.eng.tst.unlabeled.tsv) and save their outputs to `conll03.eng.tst.sparse.tsv` and `conll03.eng.tst.dense.tsv`.
* Write a report describing your approaches, results, and analysis in latex using the [ACL template](../tree/master/latex/).

## Submission

* Compress your code, output, and report into `hw4.zip` and submit to: https://canvas.emory.edu/courses/29596/assignments/34120