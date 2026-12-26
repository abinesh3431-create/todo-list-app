# To-Do List App

A simple to-do list app built with HTML, CSS, and JavaScript in one file (`index.html`). No libraries are used.

## Features

- Add a task
- Mark a task as done (click the checkbox)
- Delete a task
- Tasks are saved in the browser using `localStorage`, so they stay after refreshing the page

## How to use

1. Open `index.html` in a browser.
2. Type a task and click **Add** (or press Enter).
3. Tick the checkbox when the task is done, or click **Delete** to remove it.

## How it works

Tasks are stored as a JavaScript array of objects like `{ text: 'Study', done: false }`. After every change, the array is saved with `localStorage.setItem()` and loaded again with `localStorage.getItem()` when the page opens.
