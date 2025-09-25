# 🧪 JavaScript Day 5 – Arrays Lab

## 🎯 Goal:

Practice working with arrays, their methods, and the concept of deep copy in JavaScript. Use loops, functions, and conditional statements.

---

### 🔹 Task 1: Favorite Movies List

**✅ Instructions:**

1. Create an array of 5 of your favorite movies.
2. Add a movie at the beginning and at the end .
3. Remove the first and last movies .
4. Check if a specific movie (e.g., "Inception") is in the array .
5. If it exists, print `"Yes, it's in the list"`. If not, print `"No, it's not there"`.

---

### 🔹 Task 2: Slice & Splice Practice

**✅ Instructions:**

1. Create an array of 6 fruits.
2. Use `slice()` to extract the 2nd to 4th items into a new array and print them.
3. Use `splice()` to remove 2 elements from index 1 and insert 2 new fruits.
4. Print the updated original array.

---

### 🔹 Task 3: Deep Copy & Edit

**✅ Instructions:**

1. Create an array called `originalBooks` with 4 book names.
2. Create a **deep copy** of the array using a `for` loop.
3. In the copied array, use `push()` to add a new book.
4. Print both arrays and show they are not affected by each other.

```js
// Example expected output
Original Books: ["Book A", "Book B", "Book C", "Book D"]
Copied Books: ["Book A", "Book B", "Book C", "Book D", "Book E"]
```

---

### 🔹 Task 4: Word Cleaner Function

**✅ Instructions:**

1. Create a function that:
   - Takes an array of words
   - Loops through it using `for`
   - If the word length is greater than 3, keep it
   - Otherwise, remove it
2. Return the cleaned array.
3. Call the function and print the result.

```js
var words = ["hi", "code", "js", "loop", "fun", "play"];
cleanWords(words);
// Expected output: ["code", "loop", "play"]
```

---

## ✅ Concepts Covered:

- Array methods (`push`, `pop`, `shift`, `unshift`, `splice`, `slice`, `includes`, `join`)
- `for` loop and `if` conditions
- Deep copy using `for`
- Functions with array parameters

---

## 🚀 Try these tasks in your JavaScript console or editor!
