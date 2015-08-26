**Description:**

This method is similar to [ElementAt](https://github.com/Fermium-co/LINQ4ES2015/wiki/Distinct) . However if an collection is empty or index is invalid instead of throwing an exception return value will be null. 

**Sample:**

```javascript

let empty = [];
let items = ['One', 'Two', 'Three', 'Four', 'Five', 'Six', 'Seven', 'Eight', 'Nine', 'Ten'];

let elementAtOrDefault = items.asEnumerable().elementAtOrDefault(5);
console.log(elementAtOrDefault);

elementAtOrDefault = empty.asEnumerable().elementAtOrDefault(5);
console.log(elementAtOrDefault);

```