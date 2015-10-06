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
`qualtricsSum()` takes an array of cells and outputs the sum of the values of those cells into the designated `output` cell. 

### hideBox(cells)
`hideBox()` takes either an array of cells or a single cell and sets it's visibility attribute to hidden.

### cell(string, qid)
`cell()` takes a string name, `string`, and a question ID, `qid`, and returns the matching cell as a page element.

### isCell(string, qid)
`isCell()` returns true or false depending on whether or not the string and question ID passed to it are valid inputs for a cell. Right now, it doesn't test if that cell actually exists, merely that the input is in the valid format to be a cell.

### isCellArray(array)
`isCellArray()` returns true or false depending on whether or not the array passed to it is an array of `<td>` elements from a table.

### cellRange(startCell, endCell, qid)
`cellRange()` returns an array of cells, namely the rectangle of cells formed by designating the upper left hand corner as the `startCell` and the lower right hand corner as the `endCell`. It must also be passed a question ID, `qid`. 

### mathCalc(origString, output, qid)
`mathCalc()` takes a string, an output cell, and a question ID, computes the operation, and puts the output into the designated output cell. Currently, `mathCalc()` supports using `+ - * / ( )` as operators, and cells are written using only their Excel-style reference. 
Example: `mathCalc("A1 + B1 - C1", cell("D1"), "QID1");`

### qualtricsMath(equation, output, qid, watchCells)
`qualtricsMath()` wraps the mathCalc() function with the `watchSet()` function so that the calculation is updated each time the cell values are updated. `qualtricsMath()` has an additional optional argument, `watchCells` that can be an array of cells that should be watched instead of automatically watching the cells contained in the `equation`-string. For example, if you're using `qualtricsMath()` to compute a value from cells that are automatically generated, where the user doesn't input any values into these cells, you should pass `watchCells` to `qualtricsMath()` as an array of cells that the generated cells are computed from, so that when the user updates those, the math-function also updates. 

### setDefaultValue(cells, values)
`setDefaultValue()` takes either a single cell and a single value, or an array of cells and an array of values, and sets the value of each cell to the value(s) passed.

### qualtricsPercentage(equation, output, qid, watchCells)
`qualtricsPercentage()` does the same as `qualtricsMath()`, with the exception of formatting the output as if it were a percentage (multiplying the value by 100 and appending a `%` to the end of the string). 