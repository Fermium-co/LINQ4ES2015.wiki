**Description:**

This method creates a set of sequential integers. This method receives 2 arguments , 
the first value will be first item of sequence and the second determines the number of integers.

**Samples:**

```javascript

let range = Linq.range(12, 20).toArray();
for (var index = 0; index < range.length; index++)
  console.log(range[index]);

```