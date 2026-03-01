# JavaScript Homework — Build a Simple To-Do List

## Objective

In this assignment you will build a small interactive **To-Do List web app** using JavaScript.

The goal is to practice working with:

- DOM manipulation
- Events
- Creating elements dynamically
- Basic JavaScript logic

---

## What You Will Build

You will create a webpage where users can:

1. Type a task into an input field
2. Click a button to add the task
3. See the task appear in a list
4. Click a task to remove it from the list

Example:

```
My Todo List

[ Buy groceries ]  [Add Task]

• Buy groceries
• Finish homework
• Walk the dog
```

If a user clicks **Buy groceries**, it should be removed from the list.

---

## Starter Code

Use the following HTML file to start your project.

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Todo App</title>
  </head>
  <body>
    <h1>My Todo List</h1>

    <input id="taskInput" placeholder="Enter a task" />
    <button id="addBtn">Add Task</button>

    <ul id="taskList"></ul>

    <script src="script.js"></script>
  </body>
</html>
```

Create a new file called **`script.js`** where you will write your JavaScript.

---

## Requirements

Your application must do the following:

### 1. Select the necessary elements

You will need to access:

- the input field
- the button
- the task list

Hint:

```javascript
document.querySelector();
```

---

### 2. Add a click event to the button

When the **Add Task** button is clicked:

- read the text from the input field
- create a new list item
- add it to the task list

Hint:

```javascript
addEventListener("click", ...)
```

---

### 3. Create elements dynamically

You should create new `<li>` elements using JavaScript.

Hint:

```javascript
document.createElement("li");
```

---

### 4. Add the new task to the list

Append the new `<li>` to the `<ul>`.

Hint:

```javascript
appendChild();
```

---

### 5. Clear the input field

After adding a task, the input box should become empty again.

---

### 6. Remove tasks when clicked

If a user clicks a task, it should be removed from the list.

Hint:

```javascript
element.remove();
```

---

## Expected Behavior

1. User types a task
2. User clicks **Add Task**
3. The task appears in the list
4. Clicking a task removes it

---

## Bonus Challenges (Optional)

Try these if you want to go further.

### Bonus 1 — Add tasks using the Enter key

Instead of clicking the button.

Hint: `keydown` event.

---

### Bonus 2 — Task counter

Display how many tasks exist.

Example:

```
Tasks remaining: 3
```

---

### Bonus 3 — Mark tasks as completed

Instead of removing tasks, clicking them should **cross them out**.

Example CSS:

```css
.completed {
  text-decoration: line-through;
}
```

You can add/remove this class using JavaScript.

---

## Submission

Submit the following files:

```
index.html
script.js
```

Make sure your code runs correctly in a browser.

Create a GitHub public repository and upload your files for submission.

---

## Goal of This Assignment

By completing this exercise you will learn how JavaScript can:

- interact with HTML
- respond to user actions
- dynamically update a webpage
