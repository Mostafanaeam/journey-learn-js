# 🌐 Advanced JavaScript Cheat Sheet

---

## 🔬 Deep Language Mechanics

### Execution Context & Hoisting

- **Concept**: JS creates execution contexts (global, function, block). Variables/functions are hoisted differently.
- **Key Points**:
  - `var` → hoisted, initialized as `undefined`.
  - `let`/`const` → hoisted but in _temporal dead zone_ until declared.
  - Function declarations → fully hoisted.
  - Function expressions → only variable is hoisted, not the function.
- **Example**:

```js
console.log(a); // undefined
var a = 10;

try {
  console.log(b);
} catch (e) {
  console.log("Error:", e.message);
}
let b = 20;

console.log(add(2, 3)); // 5
function add(x, y) {
  return x + y;
}

try {
  console.log(multiply(2, 3));
} catch (e) {
  console.log("Error:", e.message);
}
var multiply = function (x, y) {
  return x * y;
};
```

- **Interview Q**: _Explain the difference between hoisting of `var`, `let`, `const`, and functions._

---

### Closures

- **Concept**: Functions retain access to variables from their lexical scope even after the outer function ends.
- **Use Cases**: Data privacy, memoization, event handlers.
- **Example**:

```js
function createCounter() {
  let count = 0; // private
  return {
    inc() {
      count++;
      console.log("Count:", count);
    },
    dec() {
      count--;
      console.log("Count:", count);
    },
    get() {
      return count;
    },
  };
}
const c = createCounter();
c.inc(); // Count: 1
c.inc(); // Count: 2
c.dec(); // Count: 1
console.log(c.get()); // 1
```

- **Interview Q**: _How do closures enable encapsulation in JS?_

---

### `this` Keyword

- **Concept**: Value depends on how function is called.
- **Rules**:
  - Global → `window`/`global`.
  - Object method → object itself.
  - Arrow function → lexical `this`.
  - Explicit binding → `call`, `apply`, `bind`.
- **Example**:

```js
const obj = {
  name: "Mahmoud",
  regular() {
    return this.name;
  },
  arrow: () => this.name,
};
console.log(obj.regular()); // Mahmoud
console.log(obj.arrow()); // undefined

function greet(msg) {
  console.log(`${msg}, ${this.name}`);
}
const person = { name: "JS Dev" };
greet.call(person, "Hi"); // Hi, JS Dev
greet.apply(person, ["Hello"]); // Hello, JS Dev
const bound = greet.bind(person);
bound("Welcome"); // Welcome, JS Dev
```

- **Interview Q**: _Difference between `call`, `apply`, and `bind`?_

---

### Prototype Chain

- **Concept**: Objects inherit via prototype chain.
- **Example**:

```js
function Animal(type) {
  this.type = type;
}
Animal.prototype.speak = function () {
  console.log(`The ${this.type} makes a sound.`);
};

function Dog(name) {
  this.type = "dog";
  this.name = name;
}
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;
Dog.prototype.speak = function () {
  console.log(`${this.name} barks!`);
};

const rex = new Dog("Rex");
rex.speak(); // Rex barks!
```

- **Interview Q**: _How does JS implement inheritance without classes?_

---

## ⚙️ Asynchronous & Concurrency

### Event Loop

- **Concept**: JS is single-threaded; async handled via event loop.
- **Microtasks**: Promises, `queueMicrotask`.
- **Macrotasks**: `setTimeout`, I/O.
- **Example**:

```js
console.log("Start");
setTimeout(() => console.log("Timeout"), 0);
Promise.resolve().then(() => console.log("Promise"));
queueMicrotask(() => console.log("Microtask"));
console.log("End");
// Output: Start → End → Promise → Microtask → Timeout
```

- **Interview Q**: _Why do Promises resolve before `setTimeout`?_

---

### Generators

- **Concept**: Functions that can pause/resume with `yield`.
- **Example**:

```js
function* fib(limit) {
  let a = 0,
    b = 1;
  for (let i = 0; i < limit; i++) {
    yield a;
    [a, b] = [b, a + b];
  }
}
for (const n of fib(5)) {
  console.log(n);
} // 0,1,1,2,3
```

- **Interview Q**: _How do generators differ from async/await?_

---

## 🛠️ Advanced Object Handling

### Proxy & Reflect

- **Concept**: Proxy intercepts operations; Reflect provides default behavior.
- **Example**:

```js
const handler = {
  get(target, prop) {
    console.log(`Accessing ${prop}`);
    return prop in target ? target[prop] : "Not found";
  },
  set(target, prop, value) {
    console.log(`Setting ${prop}=${value}`);
    target[prop] = value;
    return true;
  },
};
const user = { name: "Mahmoud" };
const proxy = new Proxy(user, handler);
console.log(proxy.name); // Accessing name → Mahmoud
console.log(proxy.age); // Accessing age → Not found
proxy.age = 30; // Setting age=30
```

- **Interview Q**: _How can Proxies be used for validation?_

---

### Symbols

- **Concept**: Unique identifiers, hidden properties.
- **Example**:

```js
const id = Symbol("id");
const user = { [id]: 123 };
console.log(user[id]); // 123
```

- **Interview Q**: _Why are Symbols useful compared to strings as keys?_

---

## 🧩 Functional & Reactive Patterns

### Currying

- **Concept**: Transform multi-arg function into sequence of single-arg functions.
- **Example**:

```js
function curryMultiply(a) {
  return (b) => (c) => a * b * c;
}
console.log(curryMultiply(2)(3)(4)); // 24
const by2 = curryMultiply(2);
const by2And3 = by2(3);
console.log(by2And3(5)); // 30
```

- **Interview Q**: _Difference between currying and partial application?_

---

## 🛡️ Robustness & Performance

### Debouncing

- **Concept**: Delay execution until pause in events.
- **Example**:

```js
function debounce(fn, delay) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}
const search = debounce((q) => console.log("Searching:", q), 500);
search("JS");
search("JS Adv"); // Only last executes after 500ms
```

- **Interview Q**: _When use debounce vs throttle?_

---

## 🚀 Cutting-Edge Features

### Optional Chaining

```js
const user = { profile: { name: "Mahmoud" } };
console.log(user.profile?.name); // Mahmoud
console.log(user.address?.city); // undefined
```

### Nullish Coalescing

```js
const val = null;
console.log(val ?? "Default"); // Default
```

### Private Class Fields

```js
class Person {
  #age = 0;
  setAge(a) {
    this.#age = a;
  }
  getAge() {
    return this.#age;
  }
}
const p = new Person();
p.setAge(25);
console.log(p.getAge()); // 25
```

---

# 🎯 Interview Prep Quick Hits

- **Hoisting**: Differences between `var`, `let`, `const`.
- **Closures**: Encapsulation, private state.
- **`this`**: Arrow vs regular functions.
- **Prototypes**: Inheritance chain.
- **Event Loop**: Micro vs macro tasks.
- **Generators**: Lazy evaluation.
- **Proxy**: Validation, logging.
- **Symbols**: Hidden properties.
- **Currying**: Functional composition.
- **Debounce/Throttle**: Performance optimization.
- **ES2020+ Features**: Optional chaining, nullish coalescing, private fields.

---

✅ This cheat sheet now gives you **explanations + extended examples + interview questions** in one place.
