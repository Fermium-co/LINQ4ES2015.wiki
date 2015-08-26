**Description:**

Concatenation is the act of combining the elements from two sequences into one larger set of data

**Samples:**

```javascript

let fruits = ['Apple', 'Orange', 'Grape'];
let vegs = ['Broccoli', 'Carrot', 'Potato'];

let fruitsAndVegs = fruits.asEnumerable().concat(vegs).toArray();

console.log('*** Cancat method combines both fruits and vegs into one array ...');
for (let index = 0; index < fruitsAndVegs.length; index++)
  console.log(fruitsAndVegs[index]);

```