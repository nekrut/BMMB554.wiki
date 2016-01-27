# Genome Assembly: An introduction  | [Slides](https://speakerdeck.com/nekrut/bmmb554-2016-lecture-3)

Genome assembly is a difficult subject. It is especially challenging to describe it without using formal mathematical reasoning. Fortunately, others have been extremely successful in achieving this goal. Perhaps the best explanation of genome  assembly logic for biological audiences was published by [Pevzner and Compeau](http://www.amazon.com/Bioinformatics-Algorithms-Active-Learning-Approach/dp/0990374602). This lecture is heavily based on [Chapter 4](https://youtu.be/Lqyh9RD5BSc?list=PLQ-85lQlPqFNGdaeGpV8dPEeSm3AChb6L). 

## Reconstructing strings from overlaps

Genomes is a string of text (well multiple strings if you consider multiple chromosomes). Let's divide it into _k_-mers (to approximate the sequencing reads). Given a string Text<sup>[s](http://rosalind.info/problems/ba3a/)</sup>, its k-mer composition Composition<sub>k</sub>(Text) is the collection of all _k_-mer substrings of Text (including repeated _k_-mers). For example,
```
Composition3(TATGGGGTGC) = {ATG, GGG, GGG, GGT, GTG, TAT, TGC, TGG}
```
Note that we have listed _k_-mers in lexicographic order (i.e., how they would appear in a dictionary) rather than in the order of their appearance in `TATGGGGTGC`. We have done this because the correct ordering of the reads is unknown when they are generated.


