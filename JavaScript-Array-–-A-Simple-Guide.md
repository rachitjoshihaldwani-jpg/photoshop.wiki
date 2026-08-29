# INTRODUCTION

A [JavaScript Array](https://www.tpointtech.com/javascript-array) is a special object used to store multiple values in a single variable. Each element has a numeric index, starting from 0, which makes arrays useful for managing lists of data.

**Creating an Array**

The simplest way to create an array is with square brackets:

const fruits = ["Apple", "Banana", "Orange"];

You can access elements using their index:

console.log(fruits[0]); // Apple
console.log(fruits[2]); // Orange
Common Array Operations

JavaScript provides many built-in methods for working with arrays:

push() – adds an element to the end.
pop() – removes the last element.
shift() – removes the first element.
unshift() – adds an element at the beginning.
includes() – checks whether an element exists.
indexOf() – finds the index of an element.
map() – creates a new array by transforming elements.
forEach() – runs a function for each element.
join() – combines array elements into a string.
Example
const numbers = [1, 2, 3, 4, 5];

const doubled = numbers.map(num => num * 2);

console.log(doubled);
// [2, 4, 6, 8, 10]

**Conclusion**

JavaScript arrays are essential for storing and managing collections of data. Understanding indexing, array methods, and iteration provides a strong foundation for JavaScript programming and web development.