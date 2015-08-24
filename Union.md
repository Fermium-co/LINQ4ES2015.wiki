**Description:**

The Union operator allows the contents of two collections to be combined into a single resultant list. 
If any duplicated items are identified, they are removed. This gives the same results
[Distinct](https://github.com/Fermium-co/LINQ4ES2015/wiki/Distinct) method and [Concat](https://github.com/Fermium-co/LINQ4ES2015/wiki/Distinct) method.

**Sample:**

```javascript

let set1 = ['A', 'a', 'B', 'C', 'D', 'D', 'E'];
let set2 = ['a', 'B', 'C', 'D', 'E', 'e', 'F'];
let union = set1.asEnumerable().union(set2, (a, b) => a.toLowerCase() === b.toLowerCase()).toArray();

console.log('Union method combines two list set1 and set2 as a unique list using comparer ...');
for (var index = 0; index < union.length; index++)
  console.log(union[index]);
```