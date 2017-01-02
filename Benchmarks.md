## Table of Contents

* [Part-of-speech tagging](#part-of-speech-tagging).
* [Sentiment analysis](#sentiment-analysis).

## Part-of-Speech Tagging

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
| Ling et al. (2015)      | **97.78** |   -   | O |

* [Guided Learning for Bidirectional Sequence Classification](http://www.aclweb.org/anthology/P07-1096), Shen et al., ACL, 2007.
* [Semi-supervised Training for the Averaged Perceptron POS Tagger](http://www.aclweb.org/anthology/E09-1087), Spoustová et al., EACL, 2009
* [Semisupervised condensed nearest neighbor for part-of-speech tagging](http://www.aclweb.org/anthology/P11-2009), Søgaard, ACL, 2011.
* [Part-of-Speech Tagging from 97% to 100%: Is It Time for Some Linguistics?](http://nlp.stanford.edu/pubs/CICLing2011-manning-tagging.pdf), Manning, CICLing, 2011.
* [Structure Regularization for Structured Prediction](http://papers.nips.cc/paper/5563-structure-regularization-for-structured-prediction.pdf), Sun, NIPS, 2014.
* [Neural Networks Leverage Corpus-wide Information for Part-of-speech Tagging](http://aclweb.org/anthology/D14-1101), Tsuboi, EMNLP, 2014
* [An Improved Tag Dictionary for Faster Part-of-Speech Tagging](http://aclweb.org/anthology/D15-1151), Moore, EMNLP, 2015.
* [Finding Function in Form: Compositional Character Models for Open Vocabulary Word Representation](https://aclweb.org/anthology/D15-1176), Ling et al., EMNLP, 2015.
* [Dynamic Feature Induction: The Last Gist to the State-of-the-Art](https://www.aclweb.org/anthology/N16-1031), Choi, NAACL, 2016.

## Sentiment Analysis

The [Stanford Sentiment Treebank](http://nlp.stanford.edu/sentiment/treebank.html) (accuracies).

| Model | Fine-grained | Binary |
|---|:-:|:-:|
| Socher et al. (2013)       | 45.7 | 85.4 |
| Kim (2014)                 | 48.0 | 87.2 |
| Kalchbrenner et al. (2014) | 48.5 | 86.8 |
| Le and Mikolov (2014)      | 48.7 | 87.8 |
| Shin et al. (2016)         | 48.8 | -    |
| Yin and Schütze (2015)     | **49.6** | **89.4** |

* [Recursive Deep Models for Semantic Compositionality Over a Sentiment Treebank](http://www.aclweb.org/anthology/D13-1170), Socher et al., ACL, 2013.
* [Distributed Representations of Sentences and Documents](http://www.jmlr.org/proceedings/papers/v32/le14.pdf), Le and Mikolov, ICML, 2014.
* [A Convolutional Neural Network for Modelling Sentences](http://www.aclweb.org/anthology/P14-1062), Kalchbrenner et al., ACL, 2014.
* [Convolutional Neural Networks for Sentence Classification](http://www.aclweb.org/anthology/D14-1181), Kim, EMNLP, 2014.
* [Multichannel Variable-Size Convolution for Sentence Classification](http://www.aclweb.org/anthology/K15-1021), Yin and Schütze, CoNLL, 2015.
* [Lexicon Integrated CNN Models with Attention for Sentiment Analysis](https://arxiv.org/abs/1610.06272), Shin et al., ArXiv, 2016.



# Named Entity Recognition

## English

Corpus from [CoNLL'03](http://www.cnts.ua.ac.be/conll2003/ner/).

* [Named entity recognition with document-specific KB tag gazetteers](http://aclweb.org/anthology/D15-1058), Radford et. al., EMNLP, 2015





# Dependency Parsing

## English

The Wall Street Journal corpus from [Penn Treebank III](https://catalog.ldc.upenn.edu/LDC99T42).

* Training: sections 2-21.
* Development: sections 22.
* EvaluationL sections 23.

| Malt, excluding punctuation | UAS | LAS |
|------|:-----:|:-----:|
| [Combining Discrete and Continuous Features for Deterministic Transition-based Dependency Parsing](http://aclweb.org/anthology/D15-1153), Zhang and Zhang, EMNLP, 2015 | 90.61 | 88.68 |
| [A Neural Probabilistic Structured-Prediction Model for Transition-Based Dependency Parsing](http://aclweb.org/anthology/P15-1117), Zhou et. al., ACL, 2015 | 93.28 | 92.35 |
| [An Effective Neural Network Model for Graph-based Dependency Parsing](http://aclweb.org/anthology/P15-1031), Pei et. al., ACL, 2015 | 93.29 | 92.13 |
| [A Re-ranking Model for Dependency Parser with Recursive Convolutional Neural Network](http://aclweb.org/anthology/P15-1112), Zhu et. al., ACL, 2015 | 93.83 | - |

| Stanford, excluding punctuation | UAS | LAS |
|------|:-----:|:-----:|
| [Semi-supervised Dependency Parsing using Bilexical Contextual Features from Auto-Parsed Data](http://aclweb.org/anthology/D15-1158), Kiperwasser and Goldberg, EMNLP, 2015 | 92.45 | - |
| [Transition-Based Dependency Parsing with Stack Long Short-Term Memory](http://aclweb.org/anthology/P15-1033), Dyer et. al., ACL, 2015 | 93.1 | 90.9 |
| [Structured Training for Neural Network Transition-Based Parsing](http://aclweb.org/anthology/P15-1032), Weiss et. al., ACL, 2015 | 94.26 | 92.41 |


* [An Improved Non-monotonic Transition System for Dependency Parsing](http://aclweb.org/anthology/D15-1162), Honnibal and Johnson, EMNLP, 2015.

## CoNLL'06

* [Efficient Inner-to-outer Greedy Algorithm for Higher-order Labeled Dependency Parsing](http://aclweb.org/anthology/D15-1154), Ma and Hovy, EMNLP, 2015.




# Coreference Resolution

* [Learning Anaphoricity and Antecedent Ranking Features for Coreference Resolution](http://aclweb.org/anthology/P15-1137), Wiseman et. al., ACL, 2015.
* [Adapting Coreference Resolution for Narrative Processing](http://aclweb.org/anthology/D15-1271), Do et. al., EMNLP, 2015.






# AMR Parsing

* [Parsing English into Abstract Meaning Representation Using Syntax-Based Machine Translation](http://aclweb.org/anthology/D15-1136), Pust et. al., EMNLP, 2015
* [Boosting Transition-based AMR Parsing with Refined Actions and Auxiliary Analyzers](http://aclweb.org/anthology/P15-2141), Wang et. al., ACL, 2015.
* [Robust Subgraph Generation Improves Abstract Meaning Representation Parsing](http://aclweb.org/anthology/P15-1095), Werling et. al., ACL, 2015.


# MNIST

http://yann.lecun.com/exdb/mnist/