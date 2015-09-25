Welcome to the qualtricsValidation wiki!

### watchSet(set, mathFunction)
`watchSet()` takes a set of cells (in array format), and a function, and calls the function whenever any of the cells in the set are edited. 

### setReadOnly(readOnlyCells)
`setReadOnly()` takes either a single cell or an array of cells, sets them to readonly, and grays them out.

### mathSum(set, output)
`mathSum()` is a background function -- you shouldn't use it directly, rather use `qualtricsMath()` instead.

### validateError(cells, color)