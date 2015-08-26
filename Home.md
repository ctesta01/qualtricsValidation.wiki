Welcome to the qualtricsValidation wiki!

### cell()
`cell("A1");`
cell() converts from an Excel-like naming convention and returns the html cell element.

`cell("A1", "QID1");`
cell() takes an optional parameter for the question ID. By default it's set to this.questionId. That only works when you're inserting JavaScript into a specific question – if you're running commands in the developer console, you must explicitly set the questionId.

## cellRange()
`cellRange("A1", "B10");`
cellRange() returns an array of cells that represent a rectangle with a corner at A1 and a corner at B10.

`cellRange("A1", "B10", "QID1");`
cellRange() also takes an optional argument for the question ID. 

### qualtricsEqual()
`qualtricsEqual(["A1", "B6", "C9"]);`
qualtricsEqual() takes an array of cells and validates them against each other. If any two are unequal, then the boxes turn pink and the next button is hidden. Once they are equal again, the next button re-appears. 

`qualtricsEqual(cellRange("A1", "B10"));`
qualtricsEqual() can also take cellRanges, since those are arrays of cells as well! 

`qualtricsEqual(["A1", "B2"], "C3", "QID1");`
As the others so far, you can specify the question ID as an optional argument.

### qualtricsMath()
`qualtricsMath("(A1 + B2 - C10) % D10", "E1");`
qualtricsMath takes an arithmetic expression (using Javascript's operators), computes the expression, and places it into the output cell (E1 in this case). 

### qualtricsNotEqual()

### qualtricsGreaterThan()

### qualtricsLessThan()

### qualtricsSum()

### hideBox()

### qualtricsSet()
`qualtricsSet(cell, value, qid)`