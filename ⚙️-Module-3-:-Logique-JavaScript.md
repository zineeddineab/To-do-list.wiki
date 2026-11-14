# Module 3 : JavaScript Logic & DOM Manipulation

| 📄 Technical Sheet - Module 3 | |
| :--- | :--- |
| **Lead Developer** : Abada Zine Eddine Ahmed | |
| **Core Technologies** : Vanilla JavaScript (ES6+), DOM API | |
| **Status** : Implemented & Integrated | |

---

## 1. Module Overview
The **Module 3** controls the dynamic behavior and core interactivity of the To-Do List application. It handles user events, manages task state changes, and updates the Document Object Model (DOM) dynamically without requiring page reloads.

## 2. Core JavaScript Logic (Implementation Example)
Below is the core script handling event listeners, task creation, completion toggling, and deletion:

```javascript
document.addEventListener('DOMContentLoaded', () => {
    const taskInput = document.getElementById('taskInput');
    const addTaskBtn = document.getElementById('addTaskBtn');
    const taskList = document.getElementById('taskList');

    // Function to add a new task
    function addTask() {
        const taskText = taskInput.value.trim();
        if (taskText === '') return;

        // Create list item elements
        const li = document.createElement('li');
        li.textContent = taskText;

        // Toggle completion status on click
        li.addEventListener('click', () => {
            li.classList.toggle('completed');
        });

        // Create delete button
        const deleteBtn = document.createElement('button');
        deleteBtn.textContent = '❌';
        deleteBtn.classList.add('delete-btn');
        deleteBtn.addEventListener('click', (e) => {
            e.stopPropagation(); // Prevent triggering the li click
            taskList.removeChild(li);
        });

        li.appendChild(deleteBtn);
        taskList.appendChild(li);
        
        // Clear input field
        taskInput.value = '';
    }

    // Event listeners
    addTaskBtn.addEventListener('click', addTask);
    taskInput.addEventListener('keypress', (e) => {
        if (e.key === 'Enter') {
            addTask();
        }
    });
});