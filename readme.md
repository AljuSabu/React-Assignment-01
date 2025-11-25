# React Q&A 

## 1. What is React.js?
React.js is an open-source JavaScript library created for building fast, interactive user interfaces. It focuses mainly on the view layer of an application and follows a component-based architecture, which helps developers break complex UIs into smaller, more manageable parts. React allows efficient updates to the user interface through its Virtual DOM system, making rendering faster and smoother.

## 2. Why is React very popular?
React has become extremely popular because of several advantages: its component-based structure promotes reusable code, its Virtual DOM dramatically improves performance, and it’s easy to learn compared to full frameworks. React also has a huge ecosystem with libraries, tools, and community support. Additionally, its flexibility allows developers to integrate it with various tech stacks and other frameworks.

## 3. Who developed React.js?
React.js was developed by engineers at **Facebook (now Meta)**, particularly by Jordan Walke. It was originally created to improve the performance and maintainability of Facebook’s dynamic UI, and it was open-sourced in 2013. Since then, it has been widely adopted across the industry.

## 4. What are the prerequisites for React?
Before learning React, it is recommended to have:
- A solid foundation in **HTML and CSS** to structure and style components.
- Strong knowledge of **JavaScript**, especially ES6 features like arrow functions, destructuring, classes, modules, promises, and spread operators.
- Basic understanding of **DOM manipulation** and how web pages work.
- Familiarity with **package managers** like npm or yarn.
These skills help you easily understand React’s syntax and workflow.

## 5. What is Vite?
Vite is a next-generation frontend build tool that offers a very fast development experience. Unlike traditional bundlers like Webpack, Vite uses native ES modules in development, which makes hot reloading almost instant. For production builds, it uses Rollup to create optimized bundles. Vite is often preferred for React projects because it’s extremely fast, lightweight, and easy to configure.

## 6. What is meant by components?
Components are the fundamental building blocks of a React application. Each component represents a part of the user interface and can handle its own logic and UI structure. Components can be reused across the app, making the code more scalable and maintainable. React supports two types of components: **functional components** and **class components**, although modern React favors functional components with hooks.

## 7. What do you mean by props in React?
Props (short for properties) are a mechanism for passing data from parent components to child components. They allow components to be dynamic and reusable. Props are immutable, meaning child components cannot modify the props they receive. This one-way data flow helps maintain predictable application behavior.

## 8. What is the difference between a library and a framework?
- **Library:** A library provides tools and functions you can call whenever you need. You control the flow of the application. React is a library because you decide how to structure your project and when to use the library's features.
- **Framework:** A framework provides a full structure and controls the flow of your application. It tells you where and how to write your code. Angular is an example of a framework.
This difference is often described as *Inversion of Control*.

## 9. What is npm and npx?
- **npm (Node Package Manager):** It is a tool used to install, update, and manage JavaScript packages. When you install Node.js, npm is included automatically.
- **npx:** A tool that comes with npm and is used to execute packages without installing them globally. For example, running `npx create-react-app` executes the package directly.

## 10. What is JSX?
JSX (JavaScript XML) is a syntax extension for JavaScript that allows developers to write HTML-like code directly inside JavaScript files. JSX makes it easier to visualize how the UI should look and improves readability. Under the hood, JSX gets compiled into React.createElement calls, which the browser can understand.

## 11. What do you mean by SPA?
SPA stands for **Single Page Application**, a type of web application that loads a single HTML page and dynamically updates the content without reloading the entire page. This results in faster navigation and a smoother user experience. React is commonly used to build SPAs because of its component-driven and efficient rendering model.

## 12. Explain Virtual DOM in React.
The Virtual DOM is an in-memory representation of the actual DOM. When a state or data change occurs, React creates a Virtual DOM tree and compares it with the previous version using a process called **diffing**. Only the affected parts of the real DOM are updated, instead of re-rendering the entire page. This makes React applications more efficient, improves performance, and provides a smoother user experience.
