# React.js – Learning Notes

This repository contains my React.js learning notes. The purpose of these notes is to document important concepts, new learnings, syntax, and practical examples that can help me revise topics quickly in the future.

The focus is on understanding React fundamentals, hooks, component management, routing, and practical implementations through small projects.

## Table of Contents

1. [Introduction to React](#1-introduction-to-react)
2. [JSX (JavaScript XML)](#2-jsx-javascript-xml)
3. [Components in React](#3-components-in-react)
4. [Default Export vs Named Export](#4-default-export-vs-named-export)
5. [Props in React](#5-props-in-react)
6. [Hooks in React](#6-hooks-in-react)
7. [State in React](#7-state-in-react)
8. [useState() Hook](#8-usestate-hook)
9. [Component Lifecycle](#9-component-lifecycle)
10. [useEffect() Hook](#10-useeffect-hook)
11. [React Router](#11-react-router)
12. [Practical Projects](#12-practical-projects)

---

## 1. Introduction to React

React.js is a JavaScript library used to build interactive and reusable user interfaces.

It allows developers to break down complex user interfaces into smaller, reusable components.

Some commonly used frontend technologies:

- HTML
- CSS
- JavaScript
- React.js

### Why React?

- Helps build reusable UI components.
- Makes it easier to manage dynamic user interfaces.
- Supports component-based development.
- Provides Hooks for managing state and other React features.
- Has a large ecosystem of libraries and tools.

## 2. JSX (JavaScript XML)

JSX is a syntax extension for JavaScript commonly used with React.

It allows us to write HTML-like syntax directly inside JavaScript, making UI code easier to read and understand.

### Example

```jsx
function App() {
    return <h1>Welcome to React World!</h1>;
}

export default App;
```

### Why JSX?

- Makes UI code easier to read and understand.
- Allows us to write HTML-like syntax inside JavaScript.
- Makes creating React elements easier.
- Supports embedding JavaScript expressions using `{}`.

**Important:** JSX is not HTML. It is transformed into JavaScript that React can understand.

---

## 3. Components in React

Components are the building blocks of a React application.

A component is a reusable piece of UI that can contain its own logic and JSX.

In React, we commonly create components using JavaScript functions.

### Example

```jsx
// Home.jsx

export function About() {
    return (
        <>
            <h1>About Us</h1>
        </>
    );
}

function Home() {
    return (
        <>
            <h1>Welcome To React World</h1>
        </>
    );
}

export default Home;
```

Here, we have created two components:

- `Home`
- `About`

We can reuse these components inside another component.

```jsx
// App.jsx

import Home, { About } from './components/Home';

function App() {
    return (
        <>
            <Home />
            <About />
        </>
    );
}

export default App;
```

### Important Points

- Component names should start with an uppercase letter.
- Components return JSX to describe the UI.
- Components can be reused multiple times.
- Components can receive data through Props.
- A component can be exported and imported into another file.

---

## 4. Default Export vs Named Export

In JavaScript and React, modules provide two primary ways to share components, functions, and variables between files:

1. Default Export
2. Named Export

The main difference lies in their import syntax and how they are exported.

### Quick Comparison

| Feature | Default Export | Named Export |
|---|---|---|
| Quantity per file | Only one default export | Multiple named exports |
| Import syntax | Without curly braces | Requires curly braces |
| Naming flexibility | Can use any local name | Uses exported name by default |
| Renaming | No `as` required | Uses `as` keyword |
| Common use | Main component or feature | Utility functions, constants, multiple components |

### 4.1 Default Export

Use `export default` to export the primary component or functionality from a file.

```jsx
// Button.jsx

function Button() {
    return <button>Click Me</button>;
}

export default Button;
```

Importing:

```jsx
// App.jsx

import Button from './Button';
```

**Explanation:**

- Curly braces are not required.
- A file can have only one default export.
- The imported component can be given any valid local name.

### 4.2 Renaming a Default Export

```jsx
// App.jsx

import MyButton from './Button';
```

Here, the component is exported as `Button` but imported as `MyButton`.

We do not need the `as` keyword to rename a default import.

### 4.3 Named Export

Use the `export` keyword to create a named export.

```jsx
// Button.jsx

export function Button() {
    return <button>Click Me</button>;
}
```

Importing:

```jsx
// App.jsx

import { Button } from './Button';
```

**Explanation:**

- Curly braces are required.
- The imported name must match the exported name by default.
- Multiple named exports can exist in the same file.

### 4.4 Renaming a Named Export

We can use the `as` keyword to rename a named export during import.

```jsx
// App.jsx

import { Button as MyButton } from './Button';
```

Here:

- `Button` is the original exported name.
- `MyButton` is the local name used inside `App.jsx`.

### 4.5 Importing Default and Named Exports Together

We can import both types of exports from the same file.

```jsx
// Button.jsx

export default function Button() {
    return <button>Click Me</button>;
}

export function Icon() {
    return <span>★</span>;
}
```

Importing:

```jsx
// App.jsx

import MyButton, { Icon as StarIcon } from './Button';
```

**Explanation:**

- `MyButton` is the default import.
- `StarIcon` is the renamed named import.
- The default import comes first, followed by named imports.

### Key Takeaways

- Default Export → Import without curly braces.
- Named Export → Import using curly braces.
- Rename Default Import → `import MyButton from './Button'`.
- Rename Named Import → `import { Button as MyButton } from './Button'`.
- Import Both → `import MyButton, { Icon } from './Button'`.

Remember: The `as` keyword is required to rename a named import, but not a default import.

---

## 5. Props in React

Props (Properties) are used to pass data from a parent component to a child component.

Props are similar to function parameters. They make components reusable by allowing us to pass different values to the same component.

### Example

```jsx
const App = (props) => {
    return <h1>Hello {props.user}</h1>;
};

export default App;
```

We can reuse the same component with different values:

```jsx
<App user="Dhanjeet" />
<App user="Priyanka" />
```

Output:

```text
Hello Dhanjeet
Hello Priyanka
```

### Using Destructuring

Instead of accessing properties using `props.user`, we can directly destructure the required properties.

```jsx
const App = ({ user }) => {
    return <h1>Hello {user}</h1>;
};
```

### Key Points

- Props are passed from parent components to child components.
- Props are read-only.
- A child component should not directly modify its received props.
- Props help make components reusable and dynamic.
- Props can contain strings, numbers, arrays, objects, functions, and even other components.

---

## 6. Hooks in React

Hooks are special functions provided by React that allow functional components to use React features such as state management, side effects, and context.

Before Hooks were introduced in React 16.8, state and lifecycle features were primarily handled using class components.

### Why do we need Hooks?

- To manage component state.
- To update the UI when state changes.
- To handle side effects.
- To reuse stateful logic between components.
- To access other React features inside functional components.

### Commonly Used React Hooks

| Hook | Purpose |
|---|---|
| `useState()` | Manages state inside functional components. |
| `useEffect()` | Handles side effects such as API calls and subscriptions. |
| `useContext()` | Accesses values from React Context. |
| `useRef()` | Stores mutable values and references DOM elements. |
| `useMemo()` | Memoizes calculated values. |
| `useCallback()` | Memoizes function references. |
| `useId()` | Generates unique IDs for accessibility-related attributes. |

**Note:** Hooks must be called at the top level of React function components or custom Hooks, not inside loops, conditions, or nested functions.

---

## 7. State in React

State is data managed by a component that can change over time.

Whenever a component's state is updated, React schedules a re-render so the UI can reflect the updated value.

> In simple term, A state of component is a variable that holds some information that may change over the lifetime of a component. Whenever the value of the state changes the component re-render itself, with updated value.

### Example: Counter Application

Consider a simple counter application:

- Initially, the counter value is 0.
- When the user clicks the increment button, the counter increases.
- React updates the UI with the new counter value.

State helps React manage dynamic data inside components.

---

## 8. useState() Hook

`useState()` is one of the fundamental React Hooks. It allows functional components to manage and maintain local state.

### Syntax

```jsx
const [counter, setCounter] = useState(5);
```

### Explanation

The `useState()` Hook returns an array containing two elements:

1. **State Variable (`counter`):** Holds the current state value.
2. **Updater Function (`setCounter`):** Used to update the state value.

Here:

- `5` is the initial value of counter.
- `counter` stores the current value.
- `setCounter` updates the counter value.

### Example

```jsx
import { useState } from "react";

const Counter = () => {

    const [counter, setCounter] = useState(5);

    const increment = () => {
        setCounter(counter + 1);
    };

    return (
        <div>
            <h1>Counter: {counter}</h1>

            <button onClick={increment}>
                Increment
            </button>
        </div>
    );
};

export default Counter;
```

### Functional Updater

When the next state depends on the previous state, prefer the functional updater form.

```jsx
setCounter(prevCounter => prevCounter + 1);
```

This ensures that the update is calculated using the latest previous state.

### Important Points

- `useState()` is used to manage local component state.
- State updates trigger a re-render.
- Never directly modify state variables.
- Use the updater function to change state.
- When updating based on previous state, prefer the functional updater.

---

## 9. Component Lifecycle

Every React component goes through different phases during its lifetime.

The main lifecycle phases are:

### 1. Mounting

The component is rendered and added to the DOM for the first time.

### 2. Updating

The component updates when its state or props change, potentially triggering a re-render.

### 3. Unmounting

The component is removed from the DOM.

### Lifecycle Overview

```text
        Component Created
                |
                v
             Mounting
                |
                v
             Updating
                |
                v
            Unmounting
```

**Note:** This is a simplified lifecycle overview. A component can update multiple times during its lifetime, and it may unmount without necessarily going through an update first.

React functional components use Hooks such as `useEffect()` to synchronize with external systems during these phases.

---

## 10. useEffect() Hook

`useEffect()` is a React Hook used to handle side effects in functional components.

Side effects are operations that interact with systems outside the component's rendering process.

### Examples of Side Effects

- Fetching data from APIs.
- Setting up timers.
- Subscribing to events.
- Adding event listeners.
- Updating document-related information.
- Cleaning up subscriptions and timers.

### Syntax

```jsx
useEffect(() => {

    // Side-effect logic

    return () => {
        // Cleanup logic
    };

}, []);
```

### Explanation

- `() => {}` is the effect callback function.
- `[]` is called the dependency array.
- The cleanup function is optional.
- The cleanup function is returned from the effect callback.

### Different Patterns of useEffect()

#### Pattern 1: Empty Dependency Array

```jsx
useEffect(() => {
    console.log("Component Mounted");
}, []);
```

**Explanation:**

- Runs after the initial mount.
- Does not re-run because of subsequent state or prop changes.
- Cleanup runs when the component unmounts.

#### Pattern 2: With Dependencies

```jsx
useEffect(() => {
    console.log("Count value is updated");
}, [count]);
```

**Explanation:**

- Runs after the initial mount.
- Runs again whenever the `count` dependency changes.
- Useful when an effect depends on a particular state or prop.

#### Pattern 3: Without Dependency Array

```jsx
useEffect(() => {
    console.log("Component Rendered");
});
```

**Explanation:**

- Runs after every committed render.
- Can cause unnecessary work if used without proper consideration.

#### Pattern 4: Cleanup Function

The cleanup function is used to clear timers, remove event listeners, or clean up subscriptions.

```jsx
useEffect(() => {

    const timer = setInterval(() => {
        setTime(prevTime => prevTime + 1);
    }, 1000);

    return () => {
        clearInterval(timer);
    };

}, []);
```

**Explanation:**

- `setInterval()` executes the callback every second.
- `clearInterval()` stops the timer.
- The cleanup function prevents the timer from continuing after the component unmounts.

### Important Points

- We can have multiple `useEffect()` Hooks inside a component.
- An empty dependency array (`[]`) runs the effect after the initial mount.
- A dependency array containing variables runs the effect after the initial mount and when those dependencies change.
- Omitting the dependency array causes the effect to run after every committed render.
- The cleanup function runs before the effect runs again and when the component unmounts.
- In React Strict Mode, effects may execute an additional setup and cleanup cycle during development to help identify bugs.

---

## 11. React Router

By default, React focuses on building user interfaces and does not provide a complete routing solution.

To implement navigation between different pages or components in a React application, we commonly use a library called **React Router**.

### Installation

Install React Router using npm:

```bash
npm install react-router-dom
```

### Important Components

| Component | Description |
|---|---|
| `BrowserRouter` | Enables client-side routing using browser history. |
| `Routes` | Acts as a container for multiple route definitions. |
| `Route` | Defines which component should render for a specific URL path. |
| `Outlet` | Renders the matching child route inside a parent route. |
| `Link` | Provides navigation between routes without a full page reload. |

### 11.1 Basic Routing

Let's assume we have four components:

- Home
- About
- Profile
- Settings

```jsx
const About = () => {
    return <h1>About Page</h1>;
};

const Profile = () => {
    return <h1>Profile Page</h1>;
};

const Settings = () => {
    return <h1>Settings Page</h1>;
};
```

Now, let's implement routing.

**main.jsx**

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";

import {
    BrowserRouter,
    Routes,
    Route
} from "react-router-dom";

import Home from "./components/Home";
import About from "./components/About";
import Profile from "./components/Profile";
import Settings from "./components/Settings";

createRoot(document.getElementById("root")).render(
    <StrictMode>
        <BrowserRouter>
            <Routes>
                <Route path="/" element={<Home />} />
                <Route path="/about" element={<About />} />
                <Route path="/profile" element={<Profile />} />
                <Route path="/settings" element={<Settings />} />
            </Routes>
        </BrowserRouter>
    </StrictMode>
);
```

### Test in Browser

After running the application, visit:

| URL | Component |
|---|---|
| `http://localhost:5173/` | Home |
| `http://localhost:5173/about` | About |
| `http://localhost:5173/profile` | Profile |
| `http://localhost:5173/settings` | Settings |

### 11.2 Nested Routing

What if we have a multi-level URL such as:

```text
/account/profile
```

One approach is to define the complete path directly:

```jsx
<Route
    path="/account/profile"
    element={<Profile />}
/>
```

However, when multiple routes belong to the same parent section, nested routing provides a better structure.

**Example:**

```jsx
import { Routes, Route } from "react-router-dom";

<Routes>
    <Route path="/account" element={<Account />}>

        <Route path="profile" element={<Profile />} />

        <Route path="settings" element={<Settings />} />

    </Route>
</Routes>
```

**Important:** The parent component must render an `<Outlet />` to display its matching child route.

```jsx
import { Outlet } from "react-router-dom";

const Account = () => {
    return (
        <div>
            <h1>Account Page</h1>

            <Outlet />
        </div>
    );
};
```

Now, when we visit:

- `/account` → Account component.
- `/account/profile` → Account component with Profile component.
- `/account/settings` → Account component with Settings component.

### 11.3 Dynamic Routing

What if we want to display dynamic content based on a value present in the URL?

For example:

```text
/user/Dhanjeet
/user/Priyanka
```

Instead of creating separate routes for every user, we can use dynamic route parameters.

**Route Definition:**

```jsx
<Route
    path="/user/:userName"
    element={<UserProfile />}
/>
```

Here, `:userName` is a dynamic URL parameter.

### useParams() Hook

React Router provides the `useParams()` Hook to retrieve dynamic parameters from the current URL.

**Example:**

```jsx
import { useParams } from "react-router-dom";

const UserProfile = () => {

    const params = useParams();

    return (
        <div>
            <h1>
                Hi {params.userName}, welcome to React.js World!
            </h1>
        </div>
    );
};

export default UserProfile;
```

### Output

For URL:

```text
/user/Dhanjeet
```

Output:

```text
Hi Dhanjeet, welcome to React.js World!
```

For URL:

```text
/user/Priyanka
```

Output:

```text
Hi Priyanka, welcome to React.js World!
```

### Important Points About useParams()

- `useParams()` is a Hook provided by React Router.
- It allows functional components to access dynamic URL parameters.
- It returns an object containing the matched route parameters.
- It should be used inside a component rendered within a Router context.

---

## 12. Practical Projects

The following projects were created to understand React concepts through practical implementation.

### 12.1 Background Changer Project

A simple project where the background color changes when color buttons are clicked.

**Concepts Covered:**
- `useState()` Hook
- State management
- Event handling
- Tailwind CSS

**Refer:** [Background Changer Notes](01bg-changer/README.md)

### 12.2 Password Generator Project

A simple project to generate passwords with customizable options. Users can choose a password length between 8 and 30 characters and select options to include numbers and special characters.

**Concepts Covered:**
- `useCallback()` Hook
- `useRef()` Hook
- `useState()` Hook
- Clipboard API

**Refer:** [Password Generator Notes](02passwordGenerator/README.md)

### 12.3 Currency Converter Project

A simple project to convert currencies.

**Concepts Covered:**
- Custom Hooks
- `useId()` Hook
- API integration
- State management

**Refer:** [Currency Converter Notes](03currencyConvertor/README.md)

### 12.4 React Router Project

A simple project to understand the `react-router-dom` library and implement navigation between different pages.

**Concepts Covered:**
- BrowserRouter
- Routes and Route
- Nested Routing
- Dynamic Routing
- useParams()
- Outlet

**Refer:** [React Router Notes](04reactRouter/README.md)

### 12.5 Mini Context & Theme Switcher Projects

Both projects were created to understand how the Context API handles state management and allows data to be shared across components without passing props through every intermediate component.

**Concepts Covered:**
- `createContext()`
- `useContext()`
- Context Provider
- Global State Management

**Refer:** [Mini Context Notes](05miniContext/README.md)

---

## Conclusion

These notes cover the fundamental concepts of React.js, including:

- JSX and Components
- Default Export and Named Export
- Props
- Hooks
- State Management using `useState()`
- Component Lifecycle
- Side Effects using `useEffect()`
- Routing using React Router
- Nested and Dynamic Routing
- Practical implementations through projects

These concepts provide a strong foundation for learning more advanced React topics and building real-world frontend applications.

**Happy Learning! 🚀**
