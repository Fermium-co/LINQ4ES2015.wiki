**Description:**

This method is similar to [first](https://github.com/Fermium-co/LINQ4ES2015/wiki/First). However instead of returning the first item in a sequence it return last item.

**Sample:**

```javascript

let items = ['One', 'Two', 'Three', 'Four', 'Five', 'Six', 'Seven', 'Eight', 'Nine', 'Ten'];

let last = items.asEnumerable().last();

console.log(last);

last = items.asEnumerable().last(item => item.length == 5);

console.log(last);

```