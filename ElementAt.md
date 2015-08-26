**Description:**

This method takes an index as an argument then return an item related to its index.

**Sample:**

```javascript

let items = ['One', 'Two', 'Three', 'Four', 'Five', 'Six', 'Seven', 'Eight', 'Nine', 'Ten'];

let elementAt = items.asEnumerable().elementAt(5);

console.log(elementAt);

```

**Description:**

If collection is empty or index is out of range an exception will be thrown.

**Sample:**

```javascript

try {
  elementAt = empty.asEnumerable().elementAt(5);
}
catch (err) {
  console.error(err.message);
}

```