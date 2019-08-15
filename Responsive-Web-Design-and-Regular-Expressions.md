# CSS grid
CSS grid is a great way of creating a grid system to create a layout for your pages. 

in order to implement 2-3 things are necessary
* display:grid
* grid-template-columns: defines grid columns width 
* grid-template-rows: defines grid rows width
* grid-template: shorthand for the above 2 properties
(to implement - grid-template: rows / columns)

the templates accept all length units

### fr
* a grid specific unit
* allows you to fill space with fractions
* 3fr 5fr: creates a portion that covers 3/8 and 5/8 respectively
* can be used in conjunction with other units of measurement


### repeat
* handy way to shorten a grid with all the same proportions
* to implement - grid template: repeat(5, 20%) / repeat(4, 25%)

### grid-column-start/grid-column-end
* defines which columns the items begin and end in within the grid
* accepts negative integers
* grid-column-end can be a lower value than grid-column-start

### grid-column
* shorthand for the above
* to implement - grid-column: start / end

### grid-row-start/grid-row-end
* defines which row the items begin and end in within the grid
* accepts negative integers
* grid-row-end can be a lower value than grid-row-start

### grid-row
* shorthand for the above
* to implement - grid-row: start / end

### span
* extends the length of a column or grid to specified length
* to implement - grid-column: span 3 / 4

### grid-area 
* shorthand for grid-column and grid-row
* to implement - grid-area: row start / column start / row end / column end

