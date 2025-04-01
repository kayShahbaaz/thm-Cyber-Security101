# JavaScript Essentials — THM Cyber Security 101

JavaScript (JS) is a **high-level scripting language** that runs on the **client-side** of web applications, making pages dynamic and interactive. It is foundational for both web development and cybersecurity.

---

## 1. Variables & Data Types

Variables are **containers** for data. Declare them using:

- `var` — older, function-scoped
- `let` — block-scoped, reassignable
- `const` — block-scoped, constant (unchangeable)

```javascript
let username = 'Alice';  // String
const age = 25;          // Number
```

### Data Types

| Type        | Description                                      | Example                        |
|-------------|--------------------------------------------------|--------------------------------|
| `String`    | Text                                             | `"hello"`                      |
| `Number`    | Integers or decimals                             | `100`, `3.14`                  |
| `Boolean`   | True or false                                    | `true`, `false`                |
| `Array`     | Ordered list of items                            | `[1, 2, 3]`                    |
| `Object`    | Collection of key-value pairs                    | `{name: "Alice", age: 25}`     |
| `Null`      | Intentionally empty/no value                     | `null`                         |
| `Undefined` | Declared but not assigned                        | `let x;`                       |

> **Analogy:** Variables are containers; data types are the contents inside them.

---

## 2. Functions

A function is a **reusable block of code** designed to perform a specific task.

```javascript
function greet(name) {
  return "Hello, " + name;
}

greet('Alice'); // Output: "Hello, Alice"
```

> **Analogy:** Functions are like recipes — you provide ingredients (inputs) and get a result (output).

---

## 3. Conditionals & Loops

### If Statements — decision-making

```javascript
if (age >= 18) {
  console.log("Adult");
} else {
  console.log("Minor");
}
```

### For Loop — repeat a fixed number of times

```javascript
for (let i = 0; i < 5; i++) {
  console.log(i); // Output: 0, 1, 2, 3, 4
}
```

### While Loop — repeat while a condition is true

```javascript
let count = 0;
while (count < 5) {
  console.log(count); // Output: 0, 1, 2, 3, 4
  count++;
}
```

> **Analogies:**
> - If Statements are like **traffic lights** — they control flow based on conditions.
> - Loops are like **roundabouts** — they keep going until a condition is met.

---

## 4. Objects & Arrays

### Objects — key-value pairs for complex data

```javascript
let person = {
  name: "John",
  age: 30,
  greet: function() { return "Hello, " + this.name; }
};

console.log(person.greet()); // Output: Hello, John
```

### Arrays — ordered collections accessed by index

```javascript
let numbers = [10, 20, 30];
console.log(numbers[1]); // Output: 20
```

> **Analogies:**
> - Objects are like **toolboxes** — they store related items (key-value pairs).
> - Arrays are like **shelves** — items stored in an ordered list, retrieved by position.

---

## 5. Events & Event Listeners

JavaScript reacts to **user interactions** (clicks, keystrokes, form submissions, etc.) through events.

```javascript
document.getElementById("btn").addEventListener("click", function() {
  alert("Button clicked!");
});
```

> **Analogies:**
> - Events are like **switches** — they trigger actions when activated.
> - Event listeners are like **receptors** — they respond when the event fires.

---

## 6. DOM Manipulation

The **DOM (Document Object Model)** represents the structure of an HTML document as a tree. JavaScript can interact with and modify this structure in real time.

### Common Methods

| Method              | Purpose                            |
|---------------------|------------------------------------|
| `getElementById()`  | Select an element by its ID        |
| `innerHTML`         | Read or change an element's content|
| `createElement()`   | Create a new HTML element          |

```javascript
document.getElementById("myDiv").innerHTML = "Updated Content!";
```

> **Analogy:** DOM Manipulation is like being a **director** — you control what appears on stage (the webpage) at any time.

---

## JavaScript in Cybersecurity

### 1. Cross-Site Scripting (XSS)

**What it is:** An attacker injects malicious JavaScript into a website. When a victim loads the page, the script runs — often stealing cookies or session tokens.

```html
<script>alert('Hacked!');</script>
```

**Prevention:**
- Sanitize all user inputs (strip/escape scripts)
- Use **Content Security Policy (CSP)** to restrict script execution
- Use secure frameworks like React or Angular that auto-escape user data

> **Analogy:** XSS is like **poisoning a well** — malicious code affects everyone who visits the site.

---

### 2. Phishing Attacks with JavaScript

JS can redirect users to fake sites or capture credentials by mimicking legitimate forms and inputs. A fake login page that secretly sends entered data to an attacker is a classic example.

> **Analogy:** Phishing with JS is like a **disguised trap** — the victim believes they're on a safe system, but they're not.

---

### 3. JavaScript-Based Browser Exploits

JS can exploit browser vulnerabilities to access sensitive data, cookies, or perform actions on behalf of the user — for example, hijacking a session by stealing session cookies.

> **Analogy:** JavaScript can act like a **spy** — silently gathering data and acting without the user's knowledge.

---

## JavaScript Debugging

### Console Logging

```javascript
console.log("Debugging message");
```

Use `console.log()` to print values to the browser console during development and debugging.

### Browser Developer Tools

Built into every modern browser, DevTools let you inspect and debug live web pages.

| Tool          | Purpose                                          |
|---------------|--------------------------------------------------|
| **Console**   | Logs JS output and errors                        |
| **Debugger**  | Set breakpoints; pause and step through code     |
| **Network**   | Monitor HTTP requests and responses              |

> **Analogy:** DevTools are like **magnifying glasses** — they let you closely inspect what's happening under the hood of a webpage.

---

## Why JavaScript Matters for Cybersecurity

1. **Web Application Attacks** — JS is the engine behind XSS, CSRF, and browser exploits. Understanding it is non-negotiable for web security.
2. **Client-Side Execution** — JS runs in the user's browser, meaning attackers can manipulate it directly without server access.
3. **Prevention** — Knowledge of JS enables you to implement secure coding practices: input validation, content security policies, and escape encoding.

---

## Master Analogy Reference

| Concept           | Analogy                                                  |
|-------------------|----------------------------------------------------------|
| Variables         | Containers storing data                                  |
| Data Types        | The contents inside the container                        |
| Functions         | Recipes — inputs in, output out                          |
| If Statements     | Traffic lights — control flow by condition               |
| Loops             | Roundabouts — keep running until condition is met        |
| Objects           | Toolboxes — store related key-value pairs                |
| Arrays            | Shelves — ordered list, accessed by position             |
| Events            | Switches — trigger actions when activated                |
| Event Listeners   | Receptors — respond when the event fires                 |
| DOM Manipulation  | A director — controls what's shown on stage              |
| XSS               | Poisoning a well — injected code harms all visitors      |
| Phishing via JS   | A disguised trap — fake safety, real harm                |
| Browser Exploits  | A spy — silent data collection without detection         |
| DevTools          | Magnifying glasses — inspect everything up close         |

---

_@kayShahbaaz_