**Description:**

This method return takes default value as an argument and checks if collection is empty returns default value 
otherwise returns new instance of source list.

**Sample:**

```javascript

let items = ['One', 'Two', 'Three', 'Four', 'Five', 'Six', 'Seven', 'Eight', 'Nine', 'Ten'];

let defaultIfEmpty = items.asEnumerable().defaultIfEmpty().toArray();
console.log(defaultIfEmpty);

```

**Description:**

If source collection is empty , a new collection will be generated and new item will be added to it.
if default value argument is not null new item is default value otherwise new item is undefined.

**Sample:**

```javascript

let empty = [];
let items = ['One', 'Two', 'Three', 'Four', 'Five', 'Six', 'Seven', 'Eight', 'Nine', 'Ten'];

defaultIfEmpty = empty.asEnumerable().defaultIfEmpty('default value').toArray();
console.log(defaultIfEmpty);

defaultIfEmpty = empty.asEnumerable().defaultIfEmpty().toArray();
console.log(defaultIfEmpty);

```