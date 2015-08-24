**Description:**

SkipWhile is the opposite of [TakeWhile](https://github.com/Fermium-co/LINQ4ES2015/wiki/TakeWhile). Again a predicate is specified but this time items that meet 
the condition are skipped. When an item is encountered that causes the predicate to return false, 
this item and all that follow it are returned.

**Samples:**

```javascript

let fruits = ['Apple', 'Banana', 'Cherry', 'Damson', 'Elderberry', 'Grape', 'Kiwi', 'Lemon', 'Melon', 'Orange'];

console.log('SkipWhile method continues skiping items unti string length be bigger or equal than 10 then return remaining items ...');
let skipWhilePartitioned = fruits.asEnumerable().skipWhile(f => f.length < 10).toArray();
for (let index = 0; index < skipWhilePartitioned.length; index++)
  console.log(skipWhilePartitioned[index]);

```