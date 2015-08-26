**Description:**

This method compares the elements of two collections. It returns all elements of first collection 
which are not present in the second collection. The following example return all elements of set1 
which is not present in set2.

**Samples:**

```javascript

let set1 = ['A', 'a', 'B', 'C', 'D', 'D', 'E'];
let set2 = ['a', 'B', 'C', 'D', 'E', 'e', 'F'];

let exceptWithoutComparer = set1.asEnumerable().except(set2).toArray();

console.log('Except method without comparer ...');

for (let index = 0; index < exceptWithoutComparer.length; index++)
  console.log(exceptWithoutComparer[index]);

let exceptWithComparer = set1.asEnumerable().except(set2, (a, b) => a.toLowerCase() === b.toLowerCase()).toArray();
```