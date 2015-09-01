**Description:**

This method reverses the items in a collection.

**Sample:**

```javascript

let numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9];
let reverse = numbers.asEnumerable().reverse().toArray();
for (let index = 0; index < reverse.length; index++)
  console.log(reverse[index]);

```