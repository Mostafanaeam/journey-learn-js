## **Part 3 — Expert & Advanced JavaScript Concepts (Enhanced)**

---

### **19) Advanced DOM Manipulation & Traversal**

**Detailed explanation:**

- Efficiently navigate the DOM tree using methods like `querySelector`, `closest`, `matches`, `children`, `parentElement`
- Event delegation is key for handling dynamic elements
- Minimize reflows/repaints: batch DOM changes
- Use templates for reusable components (`<template>` tag)

**Advanced examples**

```js
// Event delegation for dynamic elements
document.getElementById("product-list").addEventListener("click", (e) => {
  if (e.target.matches(".remove-btn")) {
    const item = e.target.closest(".product-item");
    item.remove();
  }
});

// Cloning and appending template
const template = document.querySelector("#product-template");
const clone = template.content.cloneNode(true);
document.body.appendChild(clone);

// Traversal example
const menu = document.querySelector("#menu");
console.log(menu.firstElementChild, menu.lastElementChild);
console.log(menu.children[2]); // third child
```

**Project:** _Dynamic Product Page_

- Add/remove products dynamically
- Clone templates for new items
- Event delegation for nested buttons

**Hints:**

- Minimize direct DOM queries inside loops; use delegation and caching

**Interview Questions:**

- Difference between `innerHTML` and `appendChild`
- How does event delegation improve efficiency?

---

### **20) Advanced Event Handling & Custom Events**

**Detailed explanation:**

- Create custom events with `CustomEvent`
- Use advanced `addEventListener` options: `{ once, capture, passive }`
- Properly remove listeners to prevent memory leaks

**Advanced examples**

```js
// Custom Event
const loginEvent = new CustomEvent("userLogin", { detail: { id: 101 } });
document.addEventListener("userLogin", (e) => console.log(e.detail));
document.dispatchEvent(loginEvent);

// Passive listener for scroll optimization
window.addEventListener(
  "scroll",
  (e) => {
    /* heavy computation */
  },
  { passive: true }
);
```

**Project:** _Custom Event Tracker_

- Track user interactions for analytics
- Dispatch events programmatically

**Hints:**

- Use `{ once: true }` for one-time events; avoid global variables

**Interview Questions:**

- Explain capturing vs bubbling
- When should you use passive event listeners?

---

### **21) Advanced CSS Integration via JS**

**Detailed explanation:**

- Dynamically manipulate styles via `style` and `classList`
- Update multiple elements efficiently using CSS variables
- Animate pseudo-elements via CSS variables

**Advanced examples**

```js
// Toggle classes
const box = document.querySelector(".box");
box.classList.toggle("active");

// Style multiple elements efficiently
document
  .querySelectorAll(".card")
  .forEach((c) => (c.style.border = "2px solid red"));

// Pseudo-element manipulation using CSS variables
document.documentElement.style.setProperty("--card-bg", "#f0f0f0");
```

**Project:** _Theme Switcher_

- Switch dark/light themes using CSS variables
- Animate transitions smoothly

**Hints:**

- Use CSS variables instead of inline styles for reusable changes

**Interview Questions:**

- How to minimize reflows when updating multiple elements?
- Difference between `style` property and `classList`.

---

### **22) Generators & Iterators**

**Detailed explanation:**

- Generators (`function*`) allow lazy sequences, pausing/resuming execution
- Useful for infinite streams or memory-efficient iteration
- Iterables and custom iterators via `[Symbol.iterator]`

**Advanced examples**

```js
// Generator example
function* idGen() {
  let id = 1;
  while (true) yield id++;
}
const gen = idGen();
console.log(gen.next().value); // 1
console.log(gen.next().value); // 2

// Custom iterable
const iterable = {
  [Symbol.iterator]: function* () {
    yield* ["A", "B", "C"];
  },
};
for (const val of iterable) console.log(val); // A B C
```

**Project:** _Lazy Data Loader_

- Load large datasets in chunks, display progressively
- Combine with DOM rendering

**Hints:**

- Use generators with `for..of` or `for await..of` for async streams

**Interview Questions:**

- Difference between iterable, iterator, and generator
- Use cases for generators over standard functions

---

### **23) Advanced Asynchronous Patterns**

**Detailed explanation:**

- Async iterators (`for await...of`) allow handling streaming data
- Useful for real-time APIs, WebSockets, or file streaming
- Combine with `fetch`, `ReadableStream`

**Advanced examples**

```js
async function* fetchPosts() {
  const res = await fetch("https://jsonplaceholder.typicode.com/posts");
  const data = await res.json();
  for (const post of data) yield post;
}

(async () => {
  for await (const post of fetchPosts()) {
    console.log(post.title);
  }
})();
```

**Project:** _Live Feed Viewer_

- Stream chat or posts dynamically using async iterators
- Handle updates efficiently without blocking UI

**Hints:**

- Batch DOM updates to prevent performance issues

**Interview Questions:**

- Difference between async iterator and promise
- Efficiently process large JSON streams

---

### **24) Performance Optimization & Memory Management**

**Detailed explanation:**

- Debounce/throttle events
- Minimize reflows and repaints
- WeakMap / WeakSet for memory-safe references
- Garbage collection understanding

**Advanced examples**

```js
// Debounce function
function debounce(fn, delay) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}

window.addEventListener(
  "resize",
  debounce(() => console.log("Resized"), 200)
);

// WeakMap memory-safe reference
const wm = new WeakMap();
let obj = { name: "Alice" };
wm.set(obj, "data");
obj = null; // memory freed
```

**Project:** _Optimized Dashboard_

- Real-time data visualization with hundreds of elements
- Responsive, memory-efficient

**Hints:**

- Batch DOM updates, use WeakMaps, avoid globals

**Interview Questions:**

- Difference between WeakMap and Map
- How to detect and fix memory leaks?

---

### **25) Design Patterns in JavaScript**

**Detailed explanation:**

- **Singleton:** only one instance
- **Module:** encapsulated, reusable code
- **Observer:** event-driven pub/sub pattern

**Advanced examples**

```js
// Singleton
class Logger {
  constructor() {
    if (Logger.instance) return Logger.instance;
    this.logs = [];
    Logger.instance = this;
  }
}

// Observer
class EventBus {
  constructor() {
    this.subscribers = [];
  }
  subscribe(fn) {
    this.subscribers.push(fn);
  }
  notify(data) {
    this.subscribers.forEach((fn) => fn(data));
  }
}
const bus = new EventBus();
bus.subscribe((msg) => console.log("Event:", msg));
bus.notify("Hello World");
```

**Project:** _Event-Driven To-Do App_

- Observer for UI updates
- Singleton for storage
- Module pattern for feature separation

**Hints:**

- Combine multiple patterns in large-scale apps

**Interview Questions:**

- Singleton vs Module pattern
- Use cases for Observer pattern

---

### **26) Advanced Error Handling & Retry Patterns**

**Detailed explanation:**

- Handle async errors with `try/catch`
- Retry failed requests with exponential backoff
- Global error handling with `window.onerror`

**Advanced examples**

```js
async function fetchWithRetry(url, retries = 3) {
  for (let i = 0; i < retries; i++) {
    try {
      const res = await fetch(url);
      if (!res.ok) throw new Error("HTTP error");
      return await res.json();
    } catch (e) {
      if (i === retries - 1) throw e;
      await new Promise((r) => setTimeout(r, 2 ** i * 1000));
    }
  }
}
```

**Project:** _Resilient API Client_

- Fetch critical data, retry automatically, log errors

**Hints:**

- Use exponential backoff; log errors for monitoring

**Interview Questions:**

- Implement retry logic for async requests
- Difference between sync and async error handling

---

### **27) Advanced JSON & Data Parsing**

**Detailed explanation:**

- Handle deeply nested JSON safely
- Transform data using `map`, `filter`, `reduce`, `flatMap`
- Optional chaining and nullish coalescing for safe access

**Advanced examples**

```js
const users = [
  { id: 1, name: "Alice", posts: [{ id: 101 }, { id: 102 }] },
  { id: 2, name: "Bob", posts: [{ id: 103 }] },
];

const allPostIds = users.flatMap((u) => u.posts.map((p) => p.id));
console.log(allPostIds); // [101,102,103]

const firstPost = users?.[0]?.posts?.[0]?.id ?? "No post";
console.log(firstPost); // 101
```

**Project:** _JSON Data Transformer_

- Convert raw API JSON into tables, charts, reports
- Handle missing or optional fields

**Hints:**

- Use `flatMap` and optional chaining for nested data

**Interview Questions:**

- Difference between deep and shallow clone
- How to safely access deeply nested properties?

---

### **28) Advanced Testing & Debugging**

**Detailed explanation:**

- Use `console.table`, `console.group`, `console.time` for debugging
- Unit testing: Jest, Mocha
- DOM testing: JSDOM, Cypress

**Advanced examples**

```js
console.group("User Data");
console.table([
  { id: 1, name: "Alice" },
  { id: 2, name: "Bob" },
]);
console.groupEnd();

console.time("Loop");
for (let i = 0; i < 1e6; i++) {}
console.timeEnd("Loop");
```

**Project:** _Testable Web App_

- Build features with unit and integration tests
- Measure performance with `console.time`

**Hints:**

- Automate tests for edge cases; measure performance for optimization

**Interview Questions:**

- How do you debug memory leaks?
- Difference between unit, integration, end-to-end tests?

---
