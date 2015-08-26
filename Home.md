**Welcome**

Welcome to the LINQ4ES2015 (LINQ for ES 2015) wiki

This wiki demonstrates what does each method do with a brief description and some handy samples.

To start, you should be familiar with following items:

**1- Iterables:**
An object is iterable if it defines its iteration behavior, such as what values are looped over in a for..of construct. Some built-in types, such as Array or Map, have a default iteration behavior.

**2- Generators:**
They allow you to define an iterative algorithm by writing a single function.
For example, our Where method, has a iterative algorithm, that returns items which are matched by a passed predicate.

Note: You can use our LINQ methods on any ECMA 2015 based generator function.
This is a powerful aspect of our library, because it's based on standards.

You can use [AsEnumerable](https://github.com/Fermium-co/LINQ4ES2015/wiki/AsEnumerable) method to convert arrays, objects and strings to generators.

Consider this example:
```javascript
let numericCharacters = 'Number12IsTwelve'.asEnumerable().where(num => !isNaN(num)); Characters 
```
In this sample, our numericCharacters will not be executed, because of Generator's nature.
Generators should be iterated to get executed.
Our [toArray](https://github.com/Fermium-co/LINQ4ES2015/wiki/ToArray) method, iterates a Generator, and then it returns an Array, so this method will execute the Generator Function. This is called *Deferred Execution*