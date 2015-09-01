**Description:**

This method returns the smallest values in a sequence.
The default overload which has no arguments can be used for numeric sequence

It accepts an argument as a property selector that the selected property should be numeric.


**Sample:**

```javascript

let min = numbers.asEnumerable().min();
console.log('Smallest value in numbers collection => ' + min);

let min = numbers.asEnumerable().min();
console.log('Smallest value in numbers collection => ' + min);

min = stock.asEnumerable().min(item => item.price);
console.log(Cheapest in stockitems => ' + min);

```