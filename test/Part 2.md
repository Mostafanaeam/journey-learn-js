## **Part 2 — Advanced Concepts & Asynchronous JavaScript (Expanded)**

---

### **11) Higher-Order Functions (map, filter, reduce, forEach)**

**Detailed explanation:**
Higher-order functions (HOFs) are functions that take other functions as arguments or return functions. They form the core of functional programming in JavaScript. Using HOFs allows **immutability**, **chaining**, and **cleaner, declarative code**.

- `map` → transforms each element into something new
- `filter` → selects elements meeting a condition
- `reduce` → aggregates array elements into a single value
- `forEach` → executes a function for each element (side-effect oriented)

**Advanced code examples**

```js
// map + filter + reduce chaining
const transactions = [
  { amount: 100, type: "income" },
  { amount: 50, type: "expense" },
  { amount: 200, type: "income" },
];

const netIncome = transactions
  .filter((t) => t.type === "income")
  .map((t) => t.amount * 0.9) // simulate 10% tax
  .reduce((acc, val) => acc + val, 0);

console.log(netIncome); // 270
```

```js
// HOF returning a function
const multiplier = (factor) => (x) => x * factor;
const double = multiplier(2);
console.log(double(5)); // 10
```

**Project:** _Functional Data Processor_

- Transform raw data: filter invalid entries, apply transformations, aggregate totals.
  **Hints:**
- Chain HOFs; avoid mutations; handle large datasets efficiently.

**Interview questions:**

- Can `reduce` replace `map`? Provide example.
- Difference between `forEach` and `map`.

---

### **12) Asynchronous Programming (Callbacks, Event Loop, Promises)**

**Detailed explanation:**
JavaScript is single-threaded but asynchronous via **the event loop**. Understanding microtasks and macrotasks is key to predictable async code.

- Callbacks → basic async, prone to nesting ("callback hell")
- Promises → improved readability, avoid deep nesting
- `async/await` → syntactic sugar, more intuitive, works with Promises

**Advanced examples**

```js
console.log("Start");

setTimeout(() => console.log("Timeout"), 0);
Promise.resolve().then(() => console.log("Promise"));

console.log("End");
// Output: Start, End, Promise, Timeout
```

```js
// Sequential async tasks
async function getUserData(userId) {
  try {
    const user = await fetch(
      `https://jsonplaceholder.typicode.com/users/${userId}`
    ).then((res) => res.json());
    const posts = await fetch(
      `https://jsonplaceholder.typicode.com/posts?userId=${userId}`
    ).then((res) => res.json());
    return { user, posts };
  } catch (err) {
    console.error("Failed fetching data", err);
  }
}
getUserData(1).then(console.log);
```

**Project:** _Async Dashboard_

- Fetch data from multiple APIs; show a loading spinner; combine results into a unified UI.
  **Hints:**
- Use `Promise.all` for concurrent calls, handle errors with `try/catch`, prevent UI freeze.

**Interview questions:**

- Explain event loop, call stack, and task queues.
- Difference between `.then().catch()` vs `async/await`.

---

### **13) Fetch API & AJAX**

**Detailed explanation:**
`fetch` is the modern, promise-based approach to network requests. It handles JSON, text, Blob, and streaming responses. Remember: `fetch` **does not throw for HTTP errors**, so manual checks are required.

**Advanced examples**

```js
// Fetch GET with error handling
async function getPosts() {
  const res = await fetch("https://jsonplaceholder.typicode.com/posts");
  if (!res.ok) throw new Error(`HTTP error! Status: ${res.status}`);
  const data = await res.json();
  return data;
}

getPosts().then(console.log).catch(console.error);

// POST request
async function createPost() {
  const res = await fetch("https://jsonplaceholder.typicode.com/posts", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title: "New Post", body: "Content" }),
  });
  const data = await res.json();
  console.log(data);
}
createPost();
```

**Project:** _Interactive API Explorer_

- Allow selecting API endpoints, HTTP method, headers; visualize JSON responses.
  **Hints:**
- Use modular fetch functions; implement retry logic for failed requests.

**Interview questions:**

- Why doesn’t fetch reject on 404/500?
- Difference between fetch and XHR.

---

### **14) LocalStorage & SessionStorage**

**Detailed explanation:**
Web Storage API provides **persistent key-value storage**. `localStorage` persists across sessions; `sessionStorage` clears on tab close. Only strings can be stored; objects require JSON serialization.

**Advanced examples**

```js
// Persist theme settings
const theme = { mode: "dark", fontSize: "16px" };
localStorage.setItem("theme", JSON.stringify(theme));

const savedTheme = JSON.parse(localStorage.getItem("theme"));
console.log(savedTheme.mode); // dark
```

**Project:** _User Preference Manager_

- Save theme, language, layout settings; toggle between localStorage/sessionStorage.
  **Hints:**
- Create helper functions for safe get/set; implement default fallbacks.

**Interview questions:**

- Difference between localStorage, sessionStorage, and cookies.
- How to store complex objects safely?

---

### **15) BOM (Browser Object Model) & Window Operations**

**Detailed explanation:**
BOM exposes browser environment: `window`, `history`, `location`, `navigator`. Use for navigation, scroll control, popups, and printing. Avoid manipulating window properties directly; prefer event listeners.

**Advanced examples**

```js
// Smooth scrolling
window.scrollTo({ top: 0, behavior: "smooth" });

// History manipulation
window.history.pushState({ page: "home" }, "Home", "/home");
window.history.back();

// Open new window
const win = window.open(
  "https://example.com",
  "_blank",
  "width=400,height=400"
);
win.close();
```

**Project:** _Smart Navigation Toolkit_

- Smooth scrolling, dynamic history handling, popup management.
  **Hints:**
- Debounce scroll events; consider mobile/desktop differences.

**Interview questions:**

- Difference between location.assign() and location.replace().
- How does history.pushState differ from location.href?

---

### **16) Modules & ES6 Imports/Exports**

**Detailed explanation:**
ES6 modules allow **code separation, reusability, and maintainability**. `export default` vs named exports; dynamic `import()` enables lazy loading. Avoid circular dependencies.

**Advanced examples**

```js
// utils.js
export const sum = (a, b) => a + b;
export default function multiply(a, b) {
  return a * b;
}

// app.js
import multiply, { sum } from "./utils.js";
console.log(sum(2, 3), multiply(2, 3));

// Dynamic import
async function loadModule() {
  const mod = await import("./utils.js");
  console.log(mod.sum(5, 5));
}
```

**Project:** _Modular To-Do App_

- Split code: UI, API, storage, utilities. Lazy load modules for performance.
  **Hints:**
- Use dynamic imports for rarely used modules; ensure each module has a single responsibility.

**Interview questions:**

- Difference between default and named exports.
- How to lazy-load modules in the browser?

---

### **17) Regular Expressions (Advanced Validation & Parsing)**

**Detailed explanation:**
Regex is a powerful tool for pattern matching and validation. Key concepts:

- Modifiers: `g` (global), `i` (case-insensitive), `m` (multi-line)
- Character classes: `\d`, `\w`, `\s`
- Quantifiers: `+`, `*`, `?`, `{n,m}`
- Groups, lookaheads, lookbehinds, non-capturing groups

**Advanced examples**

```js
// Extract all numbers
const str = "ID:123, Amt:50, ID:456, Amt:100";
const ids = [...str.matchAll(/ID:(\d+)/g)].map((match) => match[1]);
console.log(ids); // ["123","456"]

// Replace digits with doubled value
const result = "abc123".replace(/\d+/g, (n) => parseInt(n) * 2);
console.log(result); // abc246
```

**Project:** _Form Validator & Parser_

- Validate emails, phones, dates, extract tokens, provide suggestions.
  **Hints:**
- Avoid catastrophic backtracking; modularize regex for readability.

**Interview questions:**

- Explain greedy vs lazy quantifiers.
- How to extract all email addresses from a text?

---

### **18) Object-Oriented JS — Classes, Prototypes, Inheritance**

**Detailed explanation:**
ES6 classes are **syntactic sugar over prototype-based inheritance**. Learn:

- `static` methods and properties
- Private fields `#field`
- `super` for inheritance
- Prototypes and shared methods
- Prefer composition over deep inheritance

**Advanced examples**

```js
class Person {
  #secret = "hidden";
  constructor(name) {
    this.name = name;
  }
  greet() {
    return `Hi, I'm ${this.name}`;
  }
  revealSecret() {
    return this.#secret;
  }
}

class Employee extends Person {
  constructor(name, role) {
    super(name);
    this.role = role;
  }
  describe() {
    return `${super.greet()} - ${this.role}`;
  }
}

const e = new Employee("Alice", "Engineer");
console.log(e.describe()); // Hi, I'm Alice - Engineer
console.log(e.revealSecret()); // hidden
```

**Project:** _Inventory Management System_

- Use classes for Product, Category, Order; encapsulate sensitive data; implement CRUD, reporting, and role-based access.
  **Hints:**
- Use private fields for sensitive data; static methods for utility; prototype methods for shared behavior.

**Interview questions:**

- Difference between class syntax and constructor function.
- How does JS prototype chain differ from classical inheritance?

---
