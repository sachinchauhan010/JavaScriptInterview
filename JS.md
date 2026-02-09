# JavaScript Interview Questions

### 1. What is difference between "undefined" and "null" ?
`undefined` is the default value of
the variable that has not been assigned a specific value.
Or a function that has no explict return value.
Or a property that does not exist in an object.

```js
let x;
const doNothing = () => {};
const someObj= {
    a: "apple",
    b: "ball",
    c: "cat"
}

console.log(x);                   // undefined
console.log(doNothing());         // undefined
console.log(someObj["d"]);        // undefined
```

`null`is "**a value that represents no value**". Or `null`is the value that has been explicitly defined to a variable.

```js
let x=null;
console.log(x);                   // null
```

#### Note
```js
console.log(null == undefined)    //true
console.log(null === undefined)   //false
```

### 2. What does the `&&` operator do?
The `&&` or **Logical AND** finds the first _falsy_ expression on its operands and return it. and if not find any falsy expression then return last expression.

```js
console.log(false && "Sachin Chauhan" && 3)    // false
console.log(true && " " && 100)                // 100
```

### 3. What does `||` operator?
The `||` or `Logical OR` operator finds the first truthy expression in its operands and return it.

```js
console.log(null || 1 || undefined)  // 1

function logName(name){
    var n= name || "Sachin Chauhan"
    console.log(n);
}
logName();                   // Sachin chauhan
logName("Manish Singh");     // manish Singh
```

### 4.  Is using the + or unary plus operator the fastest way in converting a string to a number?
The + is the fastest way of converting a string to a number because it does not perform any operations on the value if it is already a number.

### 5. What is DOM?
DOM stands for Document Object Model is an interface (API) for HTML and XML documents. When the browser first reads (parses) our HTML document it creates a big object, a really big object based on the HTML document this is the DOM. It is a tree-like structure that is modeled from the HTML document.