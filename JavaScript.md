JavaScript is a scripting language that gives web pages the ability to appear to change after they've been initially loaded from the server. JavaScript is used in Projtrack to add modularity to page functions, and in the UI. Most of the scripting is imported from Bootstrap, but some has been added by hand.

JavaScript's syntax is similar enough to Java or C to be familiar, but does have a few quirks that can trip up most Java programmers. The version of JavaScript in this guide will be ECMAScript 6.

## Variables

Variables prior to ES6 were declared with the `var` keyword as follows:

`var x = 1;`

ES6 introduced two new keywords: `let` and `const`.

### Mutable Variables

The `let` keyword declares a true variable with a mutable value. For example,

```
let x = 1;
x = 2;
console.log(2);
```

Will give the response `2` because `x` has been declared as a variable.

### Constants

Constants are declared with the `const` keyword and are **immutable values**.

```
const x = 1;
x = 2;
```

Is invalid because the name `x` has been assigned to an immutable value. This is good for assigning some value that you want to reuse to an easily-recalled name.

## Functions

Functions in ES6 are a little different than they had been before. While you may still use the traditional

```
function add(x,y) {
  return x+y;
}
```

syntax, ES6 also introduces more compact arrow functions in the form

```
const add = (x,y) => {
  return x+y;
}
```

While convenient due to visibly treating functions as variables, you may also enclose an arrow function in the body of another function and refer to it anonymously.