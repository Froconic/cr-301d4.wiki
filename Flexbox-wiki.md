# Flexbox Overview

Flexbox is a great way of creating responsive design.
To implement simply add the CSS selector display:flex to an element

The additional selectors at your disposal for flexbox are the following
* align-items: This aligns items within a container vertically

The values used alongside this are

* flex-start: aligns items to the top of the container
* flex-end: aligns items to the bottom of the container
* center: aligns items to the center of the container
* baseline: displays starting at the baseline of the container
* stretch: stretches to fill the container

* justify-content: This aligns items within a container horizontally

The values used alongside this are

* flex-start: aligns items to the left of the container
* flex-end: aligns items to the right of the container
* center: aligns items to the center of the container
* space-between: evenly distributes space between items
* space-around: evenly distributes space around items

* order: sets order of items within the flexbox
* can accept negative integers

* flex-direction: determines direction of alignment

The values used alongside this are

* row: aligns right to left
* row-reverse: aligns left to right
* column: aligns top to bottom
* column-reverse: aligns bottom to top

* align-self: aligns singular items
* accepts all same values as align-items

* flex-wrap: changes how items wrap within flexbox

The values used alongside this are

* wrap: wraps to next line
* nowrap: all items on same line
* wrap: reverses wrap

* flex-flow: combines both flex-wrap and flex-direction
* add a space between the values to represent both

* align-content:set multiple line alignments
* accepts all values from justify-content

