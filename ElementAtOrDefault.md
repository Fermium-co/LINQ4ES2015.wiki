**Description:**

This method is similar to [ElementAt](https://github.com/Fermium-co/LINQ4ES2015/wiki/Distinct) . However it returns null in case of either source is empty or index is out of range, instead of an exception.

**Sample:**

```javascript

let empty = [];
let items = ['One', 'Two', 'Three', 'Four', 'Five', 'Six', 'Seven', 'Eight', 'Nine', 'Ten'];

let elementAtOrDefault = items.asEnumerable().elementAtOrDefault(5);
console.log(elementAtOrDefault);

elementAtOrDefault = empty.asEnumerable().elementAtOrDefault(5);
console.log(elementAtOrDefault);

```