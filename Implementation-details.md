## Chess Challenge

The Chess Challenge consist in the development of a software to solve a more generic version of the 8-queens puzzle[[1](http://en.wikipedia.org/wiki/Eight_queens_puzzle)] where:

* The chessmen involved are not only **queens** but also **kings**, **bishops**, **rooks **and **knight**

* There are **n** chessmen to handle with **n>=0**

* The chessboard dimension is **N x M** with **N>0** and **M>0**

## Main issues to address

* *Performance issues* also in case of relatively small input configurations (**N=M~10** and **n~10**) the problem is not treatable with a *brute force solution* 

* *Find distinct solutions* adopting an iterative approach to solve the problem requires an efficient way to select only distinct valid configurations: two configurations that differ each other only by the order of the elements must be considered the same configuration

## Strategy implemented

A 

## Data Structures implemented



[1] http://en.wikipedia.org/wiki/Eight_queens_puzzle