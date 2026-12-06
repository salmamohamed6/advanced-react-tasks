## Task 2: React Hooks

**1. Purpose of useState.**
useState lets a component keep a value that changes over time and remember it between renders. It returns the current value and a function that updates it, for example const [count, setCount] = useState(0). Calling the setter updates the value and tells React to re-render so the screen shows the new value.

**2. What does useEffect do?**
useEffect is used to run side effects after the component renders, meaning work that is not part of calculating the UI: fetching data, starting a timer, adding an event listener or changing the page title. It can also return a cleanup function that removes whatever the effect started.

**3. When does useEffect run?**

- Without a dependency array it runs after every render.
- With an empty array [] it runs once, after the first render only.
- With values in the array, for example [count], it runs after the first render and again every time one of those values changes.
- The cleanup function runs before the effect runs again and when the component is removed.

## Task 2: React Hooks

**1. Purpose of useState.**
useState lets a component keep a value that changes over time and remember it between renders. It returns the current value and a function that updates it, for example const [count, setCount] = useState(0). Calling the setter updates the value and tells React to re-render so the screen shows the new value.

**2. What does useEffect do?**
useEffect is used to run side effects after the component renders, meaning work that is not part of calculating the UI: fetching data, starting a timer, adding an event listener or changing the page title. It can also return a cleanup function that removes whatever the effect started.

**3. When does useEffect run?**

- Without a dependency array it runs after every render.
- With an empty array [] it runs once, after the first render only.
- With values in the array, for example [count], it runs after the first render and again every time one of those values changes.
- The cleanup function runs before the effect runs again and when the component is removed.

## Task 3: Practical React – Counter App

The app has one state value created with useState and starts at 0. Three buttons update it: Increment adds one, Decrement subtracts one and Reset returns it to 0. The value is shown on the page and changes immediately, because every button calls the setter from useState, which makes React re-render the component.

## Bonus: Todo List

The todo list keeps an array of tasks in state. A form adds a new task to the array, each task has a delete button that removes it, and clicking a task toggles a completed flag that adds a line through it. Every change is made by creating a new array and passing it to the state setter, never by changing the old array directly.

## How to run the project

1. Install Node.js.
2. In the project folder run: npm install
3. Run: npm run dev
4. Open the local link shown in the terminal.

## Technologies used

React, JSX, useState, useEffect, Vite.
