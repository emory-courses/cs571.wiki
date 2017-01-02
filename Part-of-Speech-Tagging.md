## Part-of-Speech Tagging

* [SVMTool: A general POS tagger generator based on Support Vector Machines](http://www.cs.upc.edu/~nlp/SVMTool/lrec2004-gm.pdf), Gimenez and Marquez, LREC, 2004.
* [Guided Learning for Bidirectional Sequence Classification](http://www.aclweb.org/anthology/P07-1096), Shen et. al., ACL, 2007.
* [Part-of-Speech Tagging from 97% to 100%: Is It Time for Some Linguistics?](http://nlp.stanford.edu/pubs/CICLing2011-manning-tagging.pdf), Manning, CICLing, 2011.
* [Fast and Robust Part-of-Speech Tagging Using Dynamic Model Selection](http://www.aclweb.org/anthology/P12-2071), Choi and Palmer, ACL, 2012.

## Benchmark
The Wall Street Journal corpus from [Penn Treebank III](https://catalog.ldc.upenn.edu/LDC99T42) (accuracies).

* Training: sections 0-18.
* Development: sections 19-21.
* EvaluationL sections 22-24.

| Model | ALL | OOV | EXT |
|---|:-:|:-:|:-:|
| Manning (2011)          | 97.32 | 90.79 | O |
| Shen et. al. (2014)     | 97.33 | 89.61 |   |
| Sun (2014)              | 97.36 |   -   |   |
| Moore (2015)            | 97.36 | 91.09 | O |
| Spoustová et al. (2009) | 97.44 | 89.92 | O |
| Søgaard (2011)          | 97.50 |   -   | O |
| Tsuboi (2014)           | 97.51 | 91.64 | O |
| Choi (2016)             | 97.64 | **92.03** | O |
| Ling et al. (2015)      | 97.78 |   -   | O |


* [Guided Learning for Bidirectional Sequence Classification](http://www.aclweb.org/anthology/P07-1096), Shen et al., ACL, 2007.
* [Semi-supervised Training for the Averaged Perceptron POS Tagger](http://www.aclweb.org/anthology/E09-1087), Spoustová et al., EACL, 2009
* [Semisupervised condensed nearest neighbor for part-of-speech tagging](http://www.aclweb.org/anthology/P11-2009), Søgaard, ACL, 2011.
* [Part-of-Speech Tagging from 97% to 100%: Is It Time for Some Linguistics?](http://nlp.stanford.edu/pubs/CICLing2011-manning-tagging.pdf), Manning, CICLing, 2011.
* [Structure Regularization for Structured Prediction](http://papers.nips.cc/paper/5563-structure-regularization-for-structured-prediction.pdf), Sun, NIPS, 2014.
* [Neural Networks Leverage Corpus-wide Information for Part-of-speech Tagging](http://aclweb.org/anthology/D14-1101), Tsuboi, EMNLP, 2014
* [An Improved Tag Dictionary for Faster Part-of-Speech Tagging](http://aclweb.org/anthology/D15-1151), Moore, EMNLP, 2015.
* [Finding Function in Form: Compositional Character Models for Open Vocabulary Word Representation](https://aclweb.org/anthology/D15-1176), Ling et al., EMNLP, 2015.
* [Dynamic Feature Induction: The Last Gist to the State-of-the-Art](https://www.aclweb.org/anthology/N16-1031), Choi, NAACL, 2016.