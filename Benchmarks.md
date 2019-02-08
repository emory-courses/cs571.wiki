## Table of Contents

* [Part-of-speech tagging](#part-of-speech-tagging).
* [Named entity recognition](#named-entity-recognition).
* [Dependency parsing](#dependency-parsing).
* [Coreference resolution](#coreference-resolution).
* [Sentiment analysis](#sentiment-analysis).

## Part-of-Speech Tagging

The [Penn Treebank III](https://catalog.ldc.upenn.edu/LDC99T42): Wall Street Journal (accuracy).

* Training: sections 0-18.
* Development: sections 19-21.
* EvaluationL sections 22-24.

### Neural Models

| Model | ALL | OOV | DNN |
|---|---|:-:|:-:|
| Bonnet et al. (2018)     | **97.96**         |   -       | O |
| Akbik et al. (2018)      | 97.85 (±0.01)     |   -       | O |
| Ling et al. (2015)       | 97.78             |   -       | O |
| Choi (2016)              | 97.64             | 92.03     |   |
| Ma & Hovy (2016)         | 97.55             | **93.16** | O |
| Tsuboi (2014)            | 97.51             | 91.64     | O |
| Søgaard (2011)           | 97.50             |   -       |   |
| Spoustová et al. (2009)  | 97.44             | 89.92     |   |
| Moore (2015)             | 97.36             | 91.09     |   |
| Sun (2014)               | 97.36             |   -       |   |
| Shen et. al. (2007)      | 97.33             | 89.61     |   |
| Manning (2011)           | 97.32             | 90.79     |   |
| Santos & Zadrozny (2014) | 97.32             | 89.86     | O |

* [Morphosyntactic Tagging with a Meta-BiLSTM Model over Context Sensitive Token Encodings](http://www.aclweb.org/anthology/P18-1246), Bonnet et al., ACL, 2018.
* [Contextual String Embeddings for Sequence Labeling](http://aclweb.org/anthology/C18-1139), Akbik et al., COLING, 2018.
* [End-to-end Sequence Labeling via Bi-directional LSTM-CNNs-CRF](http://www.aclweb.org/anthology/P16-1101), Ma & Hovy, ACL, 2016.
* [Dynamic Feature Induction: The Last Gist to the State-of-the-Art](https://www.aclweb.org/anthology/N16-1031), Choi, NAACL, 2016.
* [Finding Function in Form: Compositional Character Models for Open Vocabulary Word Representation](https://aclweb.org/anthology/D15-1176), Ling et al., EMNLP, 2015.
* [An Improved Tag Dictionary for Faster Part-of-Speech Tagging](http://aclweb.org/anthology/D15-1151), Moore, EMNLP, 2015.
* [Neural Networks Leverage Corpus-wide Information for Part-of-speech Tagging](http://aclweb.org/anthology/D14-1101), Tsuboi, EMNLP, 2014.
* [Structure Regularization for Structured Prediction](http://papers.nips.cc/paper/5563-structure-regularization-for-structured-prediction.pdf), Sun, NIPS, 2014.
* [Learning Character-level Representations for Part-of-Speech Tagging](http://proceedings.mlr.press/v32/santos14.pdf), Santos & Zadrozny, ICML, 2014.
* [Part-of-Speech Tagging from 97% to 100%: Is It Time for Some Linguistics?](http://nlp.stanford.edu/pubs/CICLing2011-manning-tagging.pdf), Manning, CICLing, 2011.
* [Semisupervised condensed nearest neighbor for part-of-speech tagging](http://www.aclweb.org/anthology/P11-2009), Søgaard, ACL, 2011.
* [Semi-supervised Training for the Averaged Perceptron POS Tagger](http://www.aclweb.org/anthology/E09-1087), Spoustová et al., EACL, 2009.
* [Guided Learning for Bidirectional Sequence Classification](http://www.aclweb.org/anthology/P07-1096), Shen et al., ACL, 2007.

### Non-Neural Models

| Model | ALL | OOV | DNN |
|---|---|:-:|:-:|
| Choi (2016)              | 97.64             | 92.03     |   |
| Søgaard (2011)           | 97.50             |   -       |   |
| Spoustová et al. (2009)  | 97.44             | 89.92     |   |
| Moore (2015)             | 97.36             | 91.09     |   |
| Sun (2014)               | 97.36             |   -       |   |
| Shen et. al. (2007)      | 97.33             | 89.61     |   |
| Manning (2011)           | 97.32             | 90.79     |   |



## Named Entity Recognition

The [CoNLL'03](http://www.cnts.ua.ac.be/conll2003/ner/) shared task dataset: English.

| Approach | F1 Score | DNN |
|---|:-:|:-:|
| Akbik et al. (2018)       | **93.09** (±0.12) | O |
| Peters et al. (2018)      | 92.22 (±0.10)     | O |
| Peters et al. (2017)      | 91.93 (±0.19)     | O |
| Chiu & Nichols (2016)     | 91.62 (±0.33)     | O |
| Ma & Hovy (2016)          | 91.21             | O |
| Luo et al. (2015)         | 91.20             |   |
| Suzuki et al. (2011)      | 91.02             |   |
| Choi (2016)               | 91.00             |   |
| Lample et al. (2016)      | 90.94             | O |
| Passos et al. (2014)      | 90.90             |   |
| Lin & Wu (2009)           | 90.90             |   |
| Ratinov & Roth (2009)     | 90.57             |   |
| Turian et al. (2010)      | 90.36             |   |

* [Contextual String Embeddings for Sequence Labeling](http://aclweb.org/anthology/C18-1139), Akbik et al., COLING, 2018.
* [Deep contextualized word representations](http://aclweb.org/anthology/N18-1202), Peters et al., NAACL, 2018.
* [Semi-supervised sequence tagging with bidirectional language models](http://www.aclweb.org/anthology/P17-1161), Peters et al., ACL, 2017.
* [Named Entity Recognition with Bidirectional LSTM-CNNs](https://www.aclweb.org/anthology/Q16-1026), Chiu & Nichols, TACL, 2016.
* [End-to-end Sequence Labeling via Bi-directional LSTM-CNNs-CRF](http://www.aclweb.org/anthology/P16-1101), Ma & Hovy, ACL, 2016.
* [Neural Architectures for Named Entity Recognition](https://www.aclweb.org/anthology/N16-1030), Lample et al., NAACL, 2016.
* [Dynamic Feature Induction: The Last Gist to the State-of-the-Art](https://www.aclweb.org/anthology/N16-1031), Choi, NAACL, 2016.
* [Joint Named Entity Recognition and Disambiguation](http://aclweb.org/anthology/D15-1104), Luo et al., EMNLP, 2015.
* [Lexicon Infused Phrase Embeddings for Named Entity Resolution](http://www.aclweb.org/anthology/W14-1609), Passos et al., CoNLL, 2014.
* [Learning Condensed Feature Representations from Large Unsupervised Data Sets for Supervised Learning](http://www.aclweb.org/anthology/P11-2112), Suzuki, ACL, 2011.
* [Word Representations: A Simple and General Method for Semi-Supervised Learning](http://www.aclweb.org/anthology/P10-1040), Turian et al., ACL, 2010.
* [Design Challenges and Misconceptions in Named Entity Recognition](http://www.aclweb.org/anthology/W09-1119), Ratinov & Roth, CoNLL, 2009.
* [Phrase Clustering for Discriminative Learning](https://www.aclweb.org/anthology/P09-1116), Lin & Wu, ACL, 2009.

The [OntoNotes 5.0](https://catalog.ldc.upenn.edu/LDC2013T19) dataset for the [CoNLL'12](http://conll.cemantix.org/2012/) shared task: English.

| Approach | F1 Score | DNN |
|---|:-:|:-:|
| Chiu & Nichols (2016)       | **86.28** (±0.26) | O |
| Durrett & Klein (2014)      | 84.04             |   |

* [Named Entity Recognition with Bidirectional LSTM-CNNs](https://www.aclweb.org/anthology/Q16-1026), Chiu & Nichols, TACL, 2016.
* [A Joint Model for Entity Analysis: Coreference, Typing, and Linking](http://www.aclweb.org/anthology/Q14-1037), Durrett & Klein, TACL, 2014.



## Dependency Parsing

The [Penn Treebank III](https://catalog.ldc.upenn.edu/LDC99T42): Wall Street Journal (attachment scores).

* Training: sections 2-21.
* Development: sections 22.
* EvaluationL sections 23.

| Y&M Headrules | UAS | LAS | T/G | EXT |
|---|:-:|:-:|:-:|:-:|
| Honnibal et al. (2013)    | 91.1  | 88.9  | T | |
| Zhang and Zhang (2015)    | 91.80 | 90.68 | T | |
| Zhang and Nivre (2011)    | 92.9  | 91.8  | T | |
| Choi and McCallum (2013)  | 92.96 | 91.93 | T | |
| Koo and Collins (2010)    | 93.04 |   -   | G | |
| Ma et al. (2014)          | 93.06 |   -   | T | |
| Koo et al. (2008)         | 93.16 |   -   | G | O |
| Chen et al. (2009)        | 93.16 |   -   | G | O |
| Li et al. (2014)          | 93.19 |   -   | G | O |
| Zhou et al. (2015)        | 93.28 | 92.35 | T | O |
| Pei et. al. (2015)        | 93.29 | 92.13 | G | O |
| Carreras et al. (2008)    | 93.5  |   -   | G | O |
| Chen et al. (2013)        | 93.77 |   -   | G | O |
| Suzuki et al. (2009)      | 93.79 |   -   | G | O |
| Suzuki et al. (2011)      | 94.22 |   -   | G | O |

| Stanford | UAS | LAS | T/G | EXT |
|---|:-:|:-:|:-:|:-:|
| Goldberg and Nivre (2012) | 90.96 | 88.72 | T | |
| Honnibal et al. (2013)          | 91.0  | 88.9  | T | |
| Chen and Manning (2014)         | 91.8  | 89.6  | T | |
| Zhang and Nivre (2011)          | 93.5  | 91.9  | T | |
| Kiperwasser and Goldberg (2015) | 92.45 |   -   | | | |
| Dyer et. al. (2015)             | 93.1  | 90.9  | | | |
| Weiss et. al. (2015)            | 94.26 | 92.41 | | | |

* [Simple Semi-supervised Dependency Parsing](http://aclweb.org/anthology/P08-1068), Koo et al., ACL, 2008.
* [TAG, Dynamic Programming, and the Perceptron for Efficient, Feature-rich Parsing](), Carreras et al., CoNLL, 2008.
* [An Empirical Study of Semi-supervised Structured Conditional Models for Dependency Parsing](http://www.aclweb.org/anthology/D09-1058), Suzuki et al., EMNLP, 2009.
* [Improving Dependency Parsing with Subtrees from Auto-Parsed Data](http://www.aclweb.org/anthology/D09-1060), Chen et al., EMNLP, 2009.
* [Efficient Third-order Dependency Parsers](http://www.aclweb.org/anthology/P10-1001), Koo and Collins, ACL, 2010.
* [Learning Condensed Feature Representations from Large Unsupervised Data Sets for Supervised Learning](http://www.aclweb.org/anthology/P11-2112), Suzuki et al., ACL, 2011.
* [Transition-based Dependency Parsing with Rich Non-local Features](http://www.anthology.aclweb.org/P11-2033), Zhang and Nivre, ACL, 2011.
* [A Dynamic Oracle for Arc-Eager Dependency Parsing](http://www.aclweb.org/anthology/C12-1059), Goldberg and Nivre, COLING, 2012.
* [Transition-based Dependency Parsing with Selectional Branching](http://anthology.aclweb.org/P13-1104), Choi and McCallum, ACL, 2013.
* [Semi-supervised Feature Transformation for Dependency Parsing](http://www.aclweb.org/anthology/D13-1129), Chen et al., EMNLP, 2013.
* [Ambiguity-aware Ensemble Training for Semi-supervised Dependency Parsing](http://www.aclweb.org/anthology/P14-1043), Li et al., ACL, 2014.
* [Punctuation Processing for Projective Dependency Parsing](https://aclweb.org/anthology/P14-2128), Ma et al., ACL, 2014.
* [A Fast and Accurate Dependency Parser using Neural Networks](http://aclweb.org/anthology/D14-1082), Chen and Manning, EMNLP, 2014.
* [A Non-Monotonic Arc-Eager Transition System for Dependency Parsing](http://anthology.aclweb.org/W13-3518), Honnibal et al., CoNLL, 2015.
* [Combining Discrete and Continuous Features for Deterministic Transition-based Dependency Parsing](http://aclweb.org/anthology/D15-1153), Zhang and Zhang, EMNLP, 2015
* [Transition-Based Dependency Parsing with Stack Long Short-Term Memory](http://aclweb.org/anthology/P15-1033), Dyer et al., ACL, 2015.
* [Structured Training for Neural Network Transition-Based Parsing](http://aclweb.org/anthology/P15-1032), Weiss et al., ACL, 2015.
* [An Effective Neural Network Model for Graph-based Dependency Parsing](http://aclweb.org/anthology/P15-1031), Pei et. al., ACL, 2015.
* [A Neural Probabilistic Structured-Prediction Model for Transition-Based Dependency Parsing](http://aclweb.org/anthology/P15-1117), Zhou et al., ACL, 2015
* [Semi-supervised Dependency Parsing using Bilexical Contextual Features from Auto-Parsed Data](http://aclweb.org/anthology/D15-1158), Kiperwasser and Goldberg, EMNLP, 2015.

## Coreference Resolution

The [CoNLL 2012 shared task](http://conll.cemantix.org/2012/) dataset (F1 scores).

| Model | MUC | B<sup>3</sup> | CEAF<sub>e</sub> | CoNLL |
|---|:-:|:-:|:-:|:-:|
| Fernandes et al. (2014)   | 70.51 | 57.58 | 53.86 | 60.65 |
| Björkelund & Kuhn (2014)  | 70.72 | 58.58 | 55.61 | 61.63 |
| Durrett & Klein (2014)    | 71.24 | 58.71 | 55.18 | 61.71 |
| Martschat & Strube (2015) | 72.17 | 59.58 | 55.67 | 62.47 |
| Clark & Manning (2015)    | 72.59 | 60.44 | 56.02 | 63.02 |
| Peng et al. (2015)        | 72.22 | 60.50 | 56.37 | 63.03 |
| Wiseman et al. (2015)     | 72.60 | 60.52 | 57.05 | 63.39 |
| Wiseman et al. (2016)     | 73.42 | 61.50 | 57.70 | 64.21 |
| Clark & Manning (2016)    | 74.06 | 62.86 | 58.96 | **65.29** |

* [Latent Trees for Coreference Resolution](http://www.aclweb.org/anthology/J14-4004), Fernandes et al., CL, 2014.
* [Learning structured perceptrons for coreference Resolution with Latent Antecedents and Non-local Features](https://aclweb.org/anthology/P14-1005), Björkelund and Kuhn, ACL, 2014.
* [A Joint Model for Entity Analysis: Coreference, Typing, and Linking](http://www.aclweb.org/anthology/Q14-1037), Durrett and Klein, TACL, 2014.
* [Latent Structures for Coreference Resolution](http://www.aclweb.org/anthology/Q15-1029), Martschat and Strube, TACL, 2015.
* [Entity-Centric Coreference Resolution with Model Stacking](http://www.aclweb.org/anthology/P15-1136), Clark and Manning, ACL, 2015.
* [A Joint Framework for Coreference Resolution and Mention Head Detection](http://www.aclweb.org/anthology/K15-1002), Peng et al., CoNLL, 2015.
* [Learning Anaphoricity and Antecedent Ranking Features for Coreference Resolution](http://www.aclweb.org/anthology/P15-1137), Wiseman et al., ACL, 2015.
* [Learning Global Features for Coreference Resolution](https://aclweb.org/anthology/N16-1114), Wiseman et al., NAACL, 2016.
* [Improving Coreference Resolution by Learning Entity-Level Distributed Representations](https://www.aclweb.org/anthology/P16-1061.pdf), Clark and Manning, ACL, 2016.

## Sentiment Analysis

The [Stanford Sentiment Treebank](http://nlp.stanford.edu/sentiment/treebank.html) (accuracies).

| Model | Fine-grained | Binary |
|---|:-:|:-:|
| Socher et al. (2013)       | 45.7 | 85.4 |
| Kim (2014)                 | 48.0 | 87.2 |
| Kalchbrenner et al. (2014) | 48.5 | 86.8 |
| Le and Mikolov (2014)      | 48.7 | 87.8 |
| Shin et al. (2016)         | 48.8 | -    |
| Yin and Schütze (2015)     | 49.6 | **89.4** |
| Irsoy and Cardie (2014)    | 49.8 | 86.6 |
| Tai et al. (2015)          | **51.0** | 88.0 |

* [Recursive Deep Models for Semantic Compositionality Over a Sentiment Treebank](http://www.aclweb.org/anthology/D13-1170), Socher et al., ACL, 2013.
* [Distributed Representations of Sentences and Documents](http://www.jmlr.org/proceedings/papers/v32/le14.pdf), Le and Mikolov, ICML, 2014.
* [A Convolutional Neural Network for Modelling Sentences](http://www.aclweb.org/anthology/P14-1062), Kalchbrenner et al., ACL, 2014.
* [Convolutional Neural Networks for Sentence Classification](http://www.aclweb.org/anthology/D14-1181), Kim, EMNLP, 2014.
* [Deep Recursive Neural Networks for Compositionality in Language](https://papers.nips.cc/paper/5551-deep-recursive-neural-networks-for-compositionality-in-language.pdf), Irsoy and Cardie, NIPS, 2014.
* [Improved Semantic Representations From Tree-Structured Long Short-Term Memory Networks](http://www.aclweb.org/anthology/P15-1150), Tai et al., ACL, 2015.
* [Multichannel Variable-Size Convolution for Sentence Classification](http://www.aclweb.org/anthology/K15-1021), Yin and Schütze, CoNLL, 2015.
* [Lexicon Integrated CNN Models with Attention for Sentiment Analysis](https://arxiv.org/abs/1610.06272), Shin et al., ArXiv, 2016.



## AMR Parsing

* [Parsing English into Abstract Meaning Representation Using Syntax-Based Machine Translation](http://aclweb.org/anthology/D15-1136), Pust et. al., EMNLP, 2015
* [Boosting Transition-based AMR Parsing with Refined Actions and Auxiliary Analyzers](http://aclweb.org/anthology/P15-2141), Wang et. al., ACL, 2015.
* [Robust Subgraph Generation Improves Abstract Meaning Representation Parsing](http://aclweb.org/anthology/P15-1095), Werling et. al., ACL, 2015.