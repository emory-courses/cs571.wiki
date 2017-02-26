## Dependency Parsing

Your task is to generate a transition sequence given the gold dependency tree:

* Download [wsj-dep.trn.gold.tsv](https://github.com/emory-courses/cs571/blob/master/benchmarks/dependency-parsing/wsj-dep.trn.gold.tsv).
* Clone the [ELIT project](https://github.com/emorynlp/elit), and use its python APIs to read the dependency trees from the file (see [reader](https://github.com/emorynlp/elit/tree/master/md/reader.py), [structure](https://github.com/emorynlp/elit/tree/master/md/structure.py)).
* Generate transitions using [Nivre's arc-eager algorithm](http://www.aclweb.org/anthology/J14-2002) from the dependency trees, and save all transitions to `hw5.out`.
* Write a report describing your approaches in latex using the [ACL template](../tree/master/latex/).

## Transitions

For the following example:

```
1	Ms.	ms.	NNP	_	2	NMOD
2	Haag	haag	NNP	_	3	SUB	
3	plays	play	VBZ	_	0	ROOT
4	Elianti	elianti	NNP	_	3	OBJ
5	.	.	.	_	3	P
```

The expected transitions:

```
SHIFT
LEFT-ARC-NMOD
SHIFT
LEFT-ARC-SUB
RIGHT-ARC-ROOT
RIGHT-ARC-OBJ
REDUCE
RIGHT-ARC-P
```

Put a newline between transitions generated from every tree.

## Submission

* Compress your code, output, and report into `hw5.zip` and submit to: https://canvas.emory.edu/courses/29596/assignments/35472