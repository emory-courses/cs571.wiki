## Document Classification

* [Learning Question Classifiers](http://www.aclweb.org/anthology/C02-1150), Li and Roth, ACL, 2002.
* [Convolutional Neural Networks for Sentence Classification](http://www.aclweb.org/anthology/D14-1181), Kim, EMNLP, 2014.

## Sentiment Analysis

* [A Sentimental Education: Sentiment Analysis Using Subjectivity Summarization Based on Minimum Cuts](http://www.aclweb.org/anthology/P04-1035), Pang and Lee, 2004.
* [Seeing stars: Exploiting class relationships for sentiment categorization with respect to rating scales
](http://www.aclweb.org/anthology/P05-1015), Pang and Lee, ACL, 2005.
* [Building the State-of-the-art in Sentiment Analysis of Tweets](http://www.aclweb.org/anthology/S/S13/S13-2053), Mohammad et al., SemEval, 2013.
* [Recursive Deep Models for Semantic Compositionality Over a Sentiment Treebank](http://www.aclweb.org/anthology/D13-1170), Socher et al., ACL, 2013.&dagger;

## Benchmark

The [Stanford Sentiment Treebank](http://nlp.stanford.edu/sentiment/treebank.html) (accuracies).

| Model | Fine-grained | Binary |
|---|:-:|:-:|
| Socher et al. (2013)       | 45.7 | 85.4 |
| Kim (2014)                 | 48.0 | 87.2 |
| Kalchbrenner et al. (2014) | 48.5 | 86.8 |
| Le and Mikolov (2014)      | 48.7 | 87.8 |
| Shin et al. (2016)         | 48.8 | -    |
| Yin and Schütze (2015)     | **49.6** | **89.4** |

The [SemEval-2016 Task 4](http://alt.qcri.org/semeval2016/task4/) dataset (average F1 scores).

| Model | Avg. F1 |
|---|:-:|:-:|
| Rouvier and Favre (2016) | 63.0 |
| Deriu et al. (2016)      | 63.3 |
| Shin et al. (2016)       | **63.8** |

* [Recursive Deep Models for Semantic Compositionality Over a Sentiment Treebank](http://www.aclweb.org/anthology/D13-1170), Socher et al., ACL, 2013.
* [Distributed Representations of Sentences and Documents](http://www.jmlr.org/proceedings/papers/v32/le14.pdf), Le and Mikolov, ICML, 2014.
* [A Convolutional Neural Network for Modelling Sentences](http://www.aclweb.org/anthology/P14-1062), Kalchbrenner et al., ACL, 2014.
* [Convolutional Neural Networks for Sentence Classification](http://www.aclweb.org/anthology/D14-1181), Kim, EMNLP, 2014.
* [Multichannel Variable-Size Convolution for Sentence Classification](http://www.aclweb.org/anthology/K15-1021), Yin and Schütze, CoNLL, 2015.
* [SwissCheese at SemEval-2016 Task 4: Sentiment Classification Using an Ensemble of Convolutional Neural Networks with Distant Supervision](https://aclweb.org/anthology/S16-1173), Deriu et al., SemEval, 2016.
* [SENSEI-LIF at SemEval-2016 Task 4: Polarity embedding fusion for robust sentiment analysis](https://www.aclweb.org/anthology/S16-1030), Rouvier and Favre, SemEval, 2016,
* [Lexicon Integrated CNN Models with Attention for Sentiment Analysis](https://arxiv.org/abs/1610.06272), Shin et al., ArXiv, 2016.