### Chess Challenge

The Chess Challenge consist in the development of a software to solve a more generic version of the 8-queens puzzle[[1](http://en.wikipedia.org/wiki/Eight_queens_puzzle)] where:

* The chessmen involved are not only **queens** but also **kings**, **bishops**, **rooks** and **knights**

* There are **n** chessmen to handle with **n>=0**

* The chessboard dimension is **N x M** with **N>0** and **M>0**

### Main issues to address

* **Performance issues** also in case of relatively small input configurations (**N=M~10** and **n~10**) the problem is not treatable with a *brute force solution* 

* **Find distinct solutions** adopting an iterative approach to solve the problem requires an efficient way to select only distinct valid configurations: two configurations that differ each other only by the order of the elements must be considered the same configuration

### Implemented Algorithm

In order to solve the puzzle an iterative approach [[2](http://en.wikipedia.org/wiki/Eight_queens_puzzle#Exercise_in_algorithm_design)] has been chosen: 

given an input list of chessmen:

1. extract a random chessman from the input list

2. add it to a temporary chessman list (initially empty)

3. Compute the checks for threats with the temporary list

4. Select all the valid configurations

5. **if** the temporary list size is equal to the input one a valid solutions is found **else** goto step **1** and use the current list in the step **2**

### Data Structures implemented

The code is structured in 4 packages under **it.fds.chesschallenge**

```
it.fds.chesschallenge.engine
```
It contains the implementation of the iterative algorithm described above

```
it.fds.chesschallenge.model.chessboard
```
The package contains an interface that models the chessboard and an implementation which memorizes the chessmen positions in a boolean matrix.

```
it.fds.chesschallenge.model.chessman
```
The packages contains the class hierarchy which implements each single chessmen. These objects have a ChessBoard instance as dependency

```
it.fds.chesschallenge.model.configuration
```
The Configuration interface models a configuration, the method **getConfigurationUniqueID()** must return an integer that uniquely identifies a configuration taking into account the issue of distinct solutions.


Last but not least the package

```
it.fds.chesschallenge.tests
```

provide unit tests for all the developed Classes.

#### References
[1] http://en.wikipedia.org/wiki/Eight_queens_puzzle
[2] http://en.wikipedia.org/wiki/Eight_queens_puzzle#Exercise_in_algorithm_design