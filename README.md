# Learning React — Core Concepts & Practical Guides

A collection of concise, practical notes and cheat sheets covering core React concepts—from JSX and state to side effects, testing, routing, and data fetching.

## Prerequisites

Before diving in, you should be comfortable with:
- **HTML & CSS** fundamentals
- **Modern JavaScript (ES6+):** arrow functions, destructuring, `.map()`, modules (`import`/`export`), and promises/`async`/`await`
- **Node.js & npm** basics

## Course Contents

1. **Quick Start & Basic Components** *(this page)*
2. [Side Effects and `useEffect`](./01-SideEffects.md)
3. [React Testing: Vitest and React Testing Library](./02-ReactTesting.md)
4. [Mocking Callbacks and Components](./03-Mocking.md)
5. [React Router](./04-ReactRouting.md)
6. [Fetching Data in React](./05-Fetching.md)

---

## Project Setup (Vite)

The fastest way to spin up a new React project is with **Vite**:

```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

---

## Quick Start and Basic Components

### What is JSX?

JSX is a syntax extension for JavaScript that lets you write HTML-like markup directly inside your JavaScript code. It looks like HTML, but it's actually JavaScript under the hood — tags like `<button>` or `<div>` get compiled into regular function calls that React uses to build the UI. JSX is used throughout React components to describe what the UI should look like, embed dynamic values with curly braces (`{}`), and nest components inside one another. It's optional, but nearly every React project uses it because it makes component markup easier to read and write.

---

### Basic components

1. **`MyButton`** — the simplest possible component.
```jsx
function MyButton() {
  return <button>I'm a button</button>;
}
```
Just a function that returns some markup.

2. **`MyApp`** — a parent component that nests `MyButton` inside it.
```jsx
function MyApp() {
  return (
    <div>
      <h1>Welcome</h1>
      <MyButton />
    </div>
  );
}
```
Shows how components can contain other components.

3. **`AboutPage`** — demonstrates JSX's "one root element" rule using a fragment (`<>...</>`).
```jsx
function AboutPage() {
  return (
    <>
      <h1>About</h1>
      <p>Hello there.</p>
    </>
  );
}
```

4. **`Profile`** — displays data from a JavaScript object using curly braces.
```jsx
function Profile() {
  return (
    <>
      <h1>{user.name}</h1>
      <img src={user.imageUrl} alt={user.name} />
    </>
  );
}
```
Shows embedding variables (`{user.name}`) and dynamic attributes (`src={user.imageUrl}`).

5. **`AdminPanel` / `LoginForm`** — illustrates conditional rendering.
```jsx
{isLoggedIn ? <AdminPanel /> : <LoginForm />}
```
One or the other renders depending on a condition.

6. **`ShoppingList`** — renders a list of items from an array using `.map()`.
```jsx
function ShoppingList() {
  const items = products.map((p) => <li key={p.id}>{p.title}</li>);
  return <ul>{items}</ul>;
}
```
Each item needs a unique `key`.

7. **`MyButton` (stateful version)** — adds a click counter using `useState`.
```jsx
import { useState } from "react";

function MyButton() {
  const [count, setCount] = useState(0);
  return (
    <button onClick={() => setCount(count + 1)}>
      Clicked {count} times
    </button>
  );
}
```
Each instance of this button remembers its own count independently.

8. **`MyApp` + `MyButton` (shared state)** — the count moves up to `MyApp` and gets passed down as a prop, so both buttons stay in sync.
```jsx
import { useState } from "react";

function MyApp() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <MyButton count={count} onClick={() => setCount(count + 1)} />
      <MyButton count={count} onClick={() => setCount(count + 1)} />
    </div>
  );
}

function MyButton({ count, onClick }) {
  return <button onClick={onClick}>Clicked {count} times</button>;
}
```
This pattern is called **lifting state up**.

9. **`NameInput` (controlled input)** — connects a form input directly to React state so React is the single source of truth.
```jsx
import { useState } from "react";

function NameInput() {
  const [name, setName] = useState("");

  return (
    <input
      value={name}
      onChange={(e) => setName(e.target.value)}
      placeholder="Enter your name"
    />
  );
}
```
Every keystroke updates state via `onChange`, and the input always displays the current `value`.

---

[Next: Side Effects and `useEffect` →](./01-SideEffects.md)
