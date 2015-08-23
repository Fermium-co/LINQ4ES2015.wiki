**Description:**

As the name may suggest, this method retrieves items from the start of a sequence. Instead of specifying 
a fixed number of results, a predicate is provided using a function. This condition is evaluated for each 
item in the collection until the first time that it returns false. The items up to but not including the false 
result are returned.
The following sample code retrieves items from the start of the array until a string with a length of ten 
or more characters is encountered.Even though further items exist in the array that pass the condition, 
these are not returned.

**Samples:**

```javascript
let fruits = ['Apple', 'Banana', 'Cherry', 'Damson', 'Elderberry', 'Grape', 'Kiwi', 'Lemon', 'Melon', 'Orange'];

console.log('TakeWhile method continues retrieving items unti string length be bigger or equal than 10 ...');
let takeWhilePartitioned = fruits.asEnumerable().takeWhile(f => f.length < 10).toArray();
for (let index = 0; index < takeWhilePartitioned.length; index++)
  console.log(takeWhilePartitioned[index]);
```