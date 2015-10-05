Welcome to the qualtricsValidation wiki!

### watchSet(set, mathFunction)
`watchSet()` takes a set of cells (in array format), and a function, and calls the function whenever any of the cells in the set are edited. 

### setReadOnly(readOnlyCells)
`setReadOnly()` takes either a single cell or an array of cells, sets them to readonly, and grays them out.

### mathSum(set, output)
`mathSum()` is a background function -- you shouldn't use it directly, rather use `qualtricsMath()` instead.

### validateError(cells, color)
`validateError()` takes either a single cell or array of cells as the `cells` argument, and turns them pink (default color) or any of the [140 named HTML colors](http://www.w3schools.com/html/html_colornames.asp). `color` is an optional argument.

### validateSuccess(cells, color)
`validateSuccess()` takes either a single cell or array of cells as the `cells` argument, and turns them white (default color) or any of the [140 named HTML colors](http://www.w3schools.com/html/html_colornames.asp). `color` is an optional argument.

### mathEqual(array)
`mathEqual()` takes an array of cells and validates that they are all equal in value. If they are equal, it calls `validateSuccess()` on the array, or if any two or more cells in the array are unequal, it calls `validateError()` on the array.

### qualtricsEqual(array, watchCells)
`qualtricsEqual()` wraps `mathEqual()` with the `watchSet()` function so that the cells are validated each time they are updated.

### mathLessThan(lessCell, greatCell)
`mathLessThan()` returns a boolean value (`true` or `false`) depending on whether or not the `lessCell`'s value is less than the `greatCell`'s value or not. It also calls `validateSuccess()` and `validateError()` accordingly.

### qualtricsLess(lessCell, greatCell)
`qualtricsLess()` wraps `mathLessThan()` with the `watchSet()` function so that the cells are validated each time they are updated.

### qualtricsSum(array, output)


### hideBox(cells)

### cell(string, qid)

### isCell(string, qid)

### isCellArray(array)

### cellRange(startCell, endCell, qid)

### mathCalc(origString, output, qid)

### qualtricsMath(equation, output, qid, watchCells)

### setDefaultValue(cells, values)

### qualtricsPercentage(equation, output, qid, watchCells)