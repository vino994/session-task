# 📘 JavaScript Data Types

## 1. What are Data Types?
A **data type** defines the kind of data a variable can hold and how JavaScript treats it in memory.  
Example: `"Hello"` is text (`string` type), while `123` is numeric (`number` type).

👉 In JavaScript, there are two categories of data types:
1. **Primitive Data Types** (simple, immutable values)
2. **Non-Primitive (Reference) Data Types** (complex structures like objects, arrays, functions)

---

## 2. Primitive Data Types
Primitives are **immutable values** stored directly in memory.  
JavaScript has **7 primitive types**:

### 🟢 a) `undefined`
Represents a variable that has been declared but not assigned a value.
```js
let a;
console.log(a);          // undefined
console.log(typeof a);   // "undefined"
