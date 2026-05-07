# Short Response: Intro to React, Components, and useState

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — Components and JSX

What is a React component, and what is JSX? Explain how JSX differs from plain HTML. Use a brief code example to support your answer.

**Your answer:**

--- A react componenet is a function that returns JSX, it is a reusable piece of your UI that has its own logic and appearance, like a button. JSX is the syntax that lets you write the HTML looking code inside your JS files. The main difference 

## Question 2 — The Build Step and Vite

A browser cannot run a `.jsx` file directly. Why not? Explain the role of a build step and what it means to "compile" code in simple terms.

**Your answer:**

--- 

## Question 3 — useState

What does `useState` return, and what are the two things you get back from it? Describe how to use those values to render data and to update that data.

**Your answer:**

--- `useState` is a react hook that returns a tuple. The first item in the tuple is the current state value and then the second is a setter function, used to update it. 

## Question 4 — Lifting State Up

What does it mean to "lift state up," and when is it necessary? Use a concrete example.

**Your answer:**

--- 'Lifting state' is when state is defined in a parent componenet so that in can be used in multiple child componenets.

## Question 5 — Bug Fix

The component below has a bug. When the user clicks "Add Cherries," the list never updates on screen. Identify what is wrong, write the corrected code, and explain **why** the original code fails in React.

```jsx
const ShoppingList = () => {
  const [items, setItems] = useState(['apples', 'bananas']);

  const addItem = () => {
    items.push('cherries');
    setItems(items);
  };

  return (
    <>
      <ul>
        {items.map((item, i) => <li key={i}>{item}</li>)}
      </ul>
      <button onClick={addItem}>Add Cherries</button>
    </>
  );
};
```

**Your answer:**

--- The bug is that `items.push()` is changing the original array, instaed of making a new one. When `setItems` is called React sees the same array it already had and skips re-rendering, since the reference is the same. 
```jsx
const addItem = () => {
  setItes([...items, 'cherries'])
}
```
Making a new copy of the array with the added item, creates a new reference for react to look at and render.
