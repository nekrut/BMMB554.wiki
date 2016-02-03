# Sequence alignment: An introduction  | [Slides](https://speakerdeck.com/nekrut/bmmb554-2016-lecture-4)

## Alignments is an evolutionary hypothesis

Look at the following alignment of two very short sequences:

```
A C - G T C G T - C
A C T G C C - T A C
```

The rows correspond to sequences from two different species. The columns represent nucleotides that are related by descent. During evolution sites that were once present in the common ancestor can be changed or deleted. An additional bases can also be inserted or deleted. The goal of alignment is to identify maximum (longest) common subsequence between DNA (or protein) fragments being compared. This logic has grand implications. By simply aligning sequences we can learn a lot about their function:

|Conservation = function|
|---------------------|
|![](http://www.bx.psu.edu/~anton/bioinf-images/cons_dubchak.png)|
|![](http://www.bx.psu.edu/~anton/bioinf-images/cons_ucsc.png)|
|Figure 4.1. Top = Dubchak et al. ([2000](http://www.ncbi.nlm.nih.gov/pubmed/10984448)). Bottom = [UCSC Genome Browser](http://genome.ucsc.edu)|

As we shall see aligning biological sequences is not an easy task. First, let's talk about some algorithmic issues. 

## The change problem

Suppose you are a cashier who's job is, generally speaking, to receive money and to give out change. Suppose that someone needs buys something that costs $9.37 and gives you a 10 dollar bill. You need to give $0.63 back in smallest possible number of coins. The US coin denominations are:
```
100 (1 dollar), 50 (half-dollar), 25 (quarter), 10 (dime), 5 (nickel), 1 (penny)
```
so:
 * you start with the largest coin smaller than the amount you need to give back = `50` 
 * repeat for the remaining $0.13 and select `10` :point_left: _recursion happens here_
 * finish with three `1` cent counts
thus you ended up with 5 (`50` + `10` + 3x[`1`]) coins.

Now (as suggested [here](http://interactivepython.org/runestone/static/pythonds/Recursion/DynamicProgramming.html)) suppose you are a cashier in a strange country where there is also a `21` cent coin is in circulation. By using the algorithm above you will still give your customer 5 coins, while the "correct" solution will certainly be giving him/her 3 `21` cent coins. So this algorithm simply does not work. 

Let's rephrase the problem. The smallest number of coins summing up to $0.63 cents (in our strange country with a `21` cent coin) will be:

 * a minimal collection of coins summing up to $0.62 plus a `1` cent coin
 * a minimal collection of coins summing up to $0.58 plus a `5` cent coin
 * a minimal collection of coins summing up to $0.53 plus a `10` cent coin
 * a minimal collection of coins summing up to $0.42 plus a `21` cent coin
 * a minimal collection of coins summing up to $0.38 plus a `25` cent coin
 * a minimal collection of coins summing up to $0.13 plus a `50` cent coin

|iteration 1|
|-----------|
|![](http://www.bx.psu.edu/~anton/bioinf-images/change1.png)|
|Figure 4.2|

Next, for each of these possibilities we will repeat this again. For example for $0.62 will consider:

 * a minimal collection of coins summing up to $0.61 plus a `1` cent coin
 * a minimal collection of coins summing up to $0.57 plus a `5` cent coin
 * a minimal collection of coins summing up to $0.52 plus a `10` cent coin
 * a minimal collection of coins summing up to $0.41 plus a `21` cent coin
 * a minimal collection of coins summing up to $0.37 plus a `25` cent coin
 * a minimal collection of coins summing up to $0.12 plus a `50` cent coin

|iteration 2|
|-----------|
|![](http://www.bx.psu.edu/~anton/bioinf-images/change2.png)|
|Figure 4.3|

and so on... You can see that this quickly becomes **very** inefficient. At every iteration we are trying to find (here shown only for `1`, `5`, `10`, and `25` denominations, but you get the idea):

[![](http://www.bx.psu.edu/~anton/bioinf-images/numCoins.png)](http://interactivepython.org/runestone/static/pythonds/Recursion/DynamicProgramming.html)

The following python [code](http://interactivepython.org/runestone/static/pythonds/Recursion/DynamicProgramming.html) ([Jupyter notebook](https://github.com/nekrut/BMMB554/blob/master/python/bmmb554-lecture4.ipynb)) implements this approach:

 ```python
def recMC(coinValueList,change):
   minCoins = change
   if change in coinValueList:
     return 1
   else:
      for i in [c for c in coinValueList if c <= change]:
         numCoins = 1 + recMC(coinValueList,change-i)
         if numCoins < minCoins:
            minCoins = numCoins
   return minCoins

print(recMC([1,5,10,25],63))
```

For `1`, `5`, `10`, and `25` denominations it will go through 67,716,925 recursive calls. Thus, although it will find the correct way to give change, you will likely loose all your customers while waiting for it to finish. 

## Dynamic programming

Instead of starting from `63` cents and going down through the tree as shown in Fig. 4.3 we will instead compute the minimal number of coins for every value from 1 to 63. To save space, let's instead assume that we need to give 11 cents in change. Let's compute a dynamic programming array for minimal number of coins between 1 and 11:

```
Amount                   0  1  2  3  4  5  6  7  8  9 10 11
Minimum number of coins  0  1  2  3  4  1  2  3  4  5  1  2
```

for amounts between `1` and `4`, we have no choice, since we have only pennies. At `5` we can either use 5 pennies or 1 nickel. According to this strategy:

[![](http://www.bx.psu.edu/~anton/bioinf-images/numCoins.png)](http://interactivepython.org/runestone/static/pythonds/Recursion/DynamicProgramming.html)

nickel wins (needs just 1 coin). From `6` to `9` we can either use all pennies (values will be 6, 7, 8, and 9) or a combination of nickel and pennies (values will be 2, 3, 4, 5). Again, smaller values win.

Here is a python [implementation](http://interactivepython.org/runestone/static/pythonds/Recursion/DynamicProgramming.html) ([Jupyter notebook](https://github.com/nekrut/BMMB554/blob/master/python/bmmb554-lecture4.ipynb)) of this approach:

```python
def dpMakeChange(coinValueList,change,minCoins,coinsUsed):
   for cents in range(change+1):
      coinCount = cents
      newCoin = 1
      for j in [c for c in coinValueList if c <= cents]:
            if minCoins[cents-j] + 1 < coinCount:
               coinCount = minCoins[cents-j]+1
               newCoin = j
      minCoins[cents] = coinCount
      coinsUsed[cents] = newCoin
   return minCoins[change]

def printCoins(coinsUsed,change):
   coin = change
   while coin > 0:
      thisCoin = coinsUsed[coin]
      print(thisCoin)
      coin = coin - thisCoin

def main():
    amnt = 63
    clist = [1,5,10,21,25]
    coinsUsed = [0]*(amnt+1)
    coinCount = [0]*(amnt+1)

    print("Making change for",amnt,"requires")
    print(dpMakeChange(clist,amnt,coinCount,coinsUsed),"coins")
    print("They are:")
    printCoins(coinsUsed,amnt)
    print("The used list is as follows:")
    print(coinsUsed)

main()
```

## Manhattan Tourist Problem

Now let's get into a multi(2)-dimensional world beautifully elaborated in Jones and Pevzner ([2004](http://www.amazon.com/Introduction-Bioinformatics-Algorithms-Computational-Molecular/dp/0262101068/)) book:

|Manhattan|
|-----|
|![](http://www.bx.psu.edu/~anton/bioinf-images/6.3.png)|
|Figure 6.3 from [JP](http://www.amazon.com/Introduction-Bioinformatics-Algorithms-Computational-Molecular/dp/0262101068/)|

The goal of this game is to visit the maximum number of attractions along a stroll across Manhattan.
Let's formalize this a bit:

 * city = _n_ x _m_ directed graph
 * node = intersection
 * edge = block
 * edge weight = number of attractions along a city block
 * start node = source
 * end node = sink

|The city...|... and a path|
|------|------|
|![](http://www.bx.psu.edu/~anton/bioinf-images/6.4a.png)|![](http://www.bx.psu.edu/~anton/bioinf-images/6.4b.png)|
|The city | and a path. Figure 6.4 from [JP](http://www.amazon.com/Introduction-Bioinformatics-Algorithms-Computational-Molecular/dp/0262101068/)|

The figure above provides a path from source to the sink, yet this path is not the longest. We can identify the optimal path recursively, but just like in the case if the change problem we will end up with a very inefficient code. Let's instead pre-fill our matrix using the following logic:

![](http://www.bx.psu.edu/~anton/bioinf-images/filling_grid.png)

This will result in the following progression:

|Creating paths...|...through the city |
|-----------|-------------|
|![](http://www.bx.psu.edu/~anton/bioinf-images/grid1.png)|![](http://www.bx.psu.edu/~anton/bioinf-images/grid2.png)|
|![](http://www.bx.psu.edu/~anton/bioinf-images/grid2.png)|![](http://www.bx.psu.edu/~anton/bioinf-images/grid4.png)|
|![](http://www.bx.psu.edu/~anton/bioinf-images/grid3.png)|![](http://www.bx.psu.edu/~anton/bioinf-images/grid6.png)|
|From [JP](http://www.amazon.com/Introduction-Bioinformatics-Algorithms-Computational-Molecular/dp/0262101068/)| |

You can see that wandering from the source may get us into a dead end. However, backtracking from the sink will always get us to source along the longest path!

## Global alignment of sequences

The difference between the finding the longest path through a city and aligning sequences is that we can actually move diagonally "through" a "block". Also, the scoring is now dependent not on the number of attractions but on the fact whether sequences match each other at a given position or not. So computing a value for a cell in the dynamic programming matrix for global alignment problem will use the following logic:

|Moving|Scoring|Parameters|
|------|-------|----------|
|![](http://www.bx.psu.edu/~anton/bioinf-images/dp_matrix_fill.png)|![](http://www.bx.psu.edu/~anton/bioinf-images/weight.png)|![](http://www.bx.psu.edu/~anton/bioinf-images/params.png)|

Let's consider `AGG` versus `AGAG`

```
      A  G  A  G
   0 -1 -2 -3 -4
A -1  1  0 -1 -2
G -2 -1  2  1  0
G -3 -1  1  1  2
```

Now we can backtrack through the matrix:

![](http://www.bx.psu.edu/~anton/bioinf-images/backtrack.png)

The gap penalties will have the following effects:

![](http://www.bx.psu.edu/~anton/bioinf-images/gap_penalties.png)

## Global versus local

In real life global alignment is often meaningless, so local alignment should be used instead:

![](http://www.bx.psu.edu/~anton/bioinf-images/g_vs_l.png)