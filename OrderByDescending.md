**Description:**

OrderByDescending specifies how a collection should be ordered.

**Sample:**

```javascript

let sortedResult = [1,3,2].asEnumerable().orderByDescending(num => num).toArray();

```

**Description:**

By using .orderByDescending(person => person.fName), we can easily order data in a source collection.
Most new developers make use of the same function twice ``` .orderByDescending(person => person.fName).orderByDescending(person => person.lName)``` and thinks that will do the ordering in multiple columns.

But it always does the order by the column you specified in the last OrderBy() method.

You should use [.thenBy](https://github.com/Fermium-co/LINQ4ES2015/wiki/ThenBy) and [.thenByDescending](https://github.com/Fermium-co/LINQ4ES2015/wiki/ThenByDescending) methods to achieve this goal.

**Sample:**

```javascript

let people = [ { fName : 'A', lName : 'A' }, { fName: 'B' , lName: 'B" } ];

let sortedPeople = people.asEnumerable().orderByDescending(p => p.fName).thenBy(p => p.lName).toArray()

```