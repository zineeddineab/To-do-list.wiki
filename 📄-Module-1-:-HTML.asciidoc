Module 1: HTML Structure and Organization

1. Module Overview

This module covers the HTML structure of the To-Do List application. It explains how the page is organized using semantic HTML elements, how users enter tasks through an input form, and how tasks are displayed inside a list container.

- Module: 1 – HTML Structure and Organization
- Technology: HTML5
- Project: To-Do List Application
- Responsible Developer: Abdelhadi Terki

---

2. Semantic HTML Structure

Semantic HTML elements describe the purpose of different parts of a webpage. They make the code easier to understand, maintain, and navigate.

The application uses the following HTML elements:

- "<!DOCTYPE html>": Declares the document as HTML5.
- "<html>": The root element of the webpage.
- "<head>": Contains metadata, the page title, and resource links.
- "<body>": Contains the visible content of the application.
- "<header>": Introduces the application and its title.
- "<main>": Contains the primary application content.
- "<section>": Groups related content, such as the task form and task list.
- "<form>": Allows users to submit new tasks.
- "<ul>": Contains the list of tasks.
- "<li>": Represents an individual task.
- "<footer>": Contains additional information at the bottom of the page.
- "<template>": Defines a reusable HTML structure for a task.

2.1 General Page Structure

The page is organized into three main areas:

Header

- Displays the application title.

Main Content

- Contains the task input form.
- Contains the task list.

Footer

- Displays additional application information.

This organization separates the different responsibilities of the interface and makes future modifications easier.

---

3. Task Input Form

The task input form allows users to enter new tasks.

3.1 HTML Implementation

The following code represents the structure of the task input form:

<section class="task-form-section">
    <h2>Add a New Task</h2>

    <form id="task-form">
        <label for="task-input">Task description</label>

        <input
            type="text"
            id="task-input"
            name="task"
            placeholder="Enter your task..."
            maxlength="150"
            required
        >

        <button type="submit" id="add-task-btn">
            Add Task
        </button>
    </form>
</section>

3.2 Explanation of the Form Elements

Form ("<form>")

- Groups the input field and submit button.
- Provides the structure for submitting a new task.

Label ("<label>")

- Provides an accessible description for the input.
- Connects to the input using the "for" attribute.

Input ("<input>")

- Allows users to enter a task description.
- Uses "type="text"" to accept text.

Input ID ("id="task-input"")

- Identifies the input element.
- Allows JavaScript and CSS to access it.

Placeholder ("placeholder")

- Displays an instruction inside the input field.

Maximum Length ("maxlength="150"")

- Limits the task description to 150 characters.

Required Attribute ("required")

- Prevents submission when the input is empty.

Submit Button ("type="submit"")

- Allows the user to submit the form.

3.3 Form Behavior

The HTML defines the structure and validation of the form. JavaScript will later handle the submission process.

The expected workflow is:

1. The user enters a task description.
2. The user clicks the Add Task button.
3. The form submits.
4. JavaScript reads the input value.
5. A new task is created and added to the task list.

---

4. Task List Container

The task list container displays all tasks created by the user.

4.1 HTML Implementation

<section class="task-list-section">
    <h2>My Tasks</h2>

    <p id="empty-state">
        No tasks yet. Add your first task!
    </p>

    <ul id="task-list">
        <!-- Tasks will be inserted here by JavaScript -->
    </ul>

    <p id="task-count">0 tasks</p>
</section>

4.2 Explanation of the List Elements

Section ("<section>")

- Groups the task list and its related information.

Heading ("<h2>")

- Identifies the section as the task list.

Empty State ("id="empty-state"")

- Displays a message when there are no tasks.

Unordered List ("<ul>")

- Acts as the container for all tasks.

Task List ID ("id="task-list"")

- Provides a unique identifier for JavaScript.

Task Counter ("id="task-count"")

- Displays the current number of tasks.

4.3 Individual Task Structure

Each task is represented by an HTML list item ("<li>"). It contains a checkbox, the task description, and a delete button.

<li>
    <input type="checkbox" class="task-checkbox">

    <span class="task-text">
        Example task
    </span>

    <button type="button" class="delete-task-btn">
        Delete
    </button>
</li>

The elements have the following responsibilities:

- Checkbox: Allows users to mark tasks as completed.
- Task Text: Displays the task description.
- Delete Button: Provides a way to remove the task.

---

5. HTML Template

Instead of manually writing the HTML structure every time a task is created, the application uses the "<template>" element.

5.1 Template Implementation

<template id="task-template">
    <li>
        <input type="checkbox" class="task-checkbox">

        <span class="task-text"></span>

        <button type="button" class="delete-task-btn">
            Delete
        </button>
    </li>
</template>

5.2 Why Use a Template?

The template provides a reusable structure for task elements.

JavaScript can:

1. Access the template using its ID.
2. Clone its content.
3. Insert the task description.
4. Add event listeners.
5. Append the new task to the list.

This avoids repeating the same HTML code for every task.

---

6. HTML and JavaScript Integration

HTML provides the elements, while JavaScript accesses them through their IDs and classes.

The following selectors are used to connect the HTML structure with JavaScript:

Form and Input

- "#task-form": Accesses the task submission form.
- "#task-input": Reads the task description.
- "#add-task-btn": Identifies the submit button.

Task List

- "#task-list": Provides access to the task container.
- "#task-template": Provides the reusable task structure.
- "#empty-state": Controls the empty-list message.
- "#task-count": Updates the displayed task count.

Individual Task Elements

- ".task-checkbox": Identifies task completion checkboxes.
- ".task-text": Identifies the task description.
- ".delete-task-btn": Identifies task deletion buttons.

«Important: JavaScript selectors must match the IDs and classes defined in the HTML. If the names are different, JavaScript will not correctly access the elements.»

---

7. Accessibility Considerations

The HTML structure follows several accessibility practices:

- Use semantic elements to organize the page.
- Associate labels with their corresponding inputs using "for" and "id".
- Use buttons with clear and descriptive text.
- Use headings in a logical order.
- Provide meaningful messages when the task list is empty.
- Use native HTML form validation through attributes such as "required".

These practices make the application easier to navigate and understand.

---

8. Conclusion

In this module, we established the HTML foundation of the To-Do List application.

The main achievements include:

- Creating a semantic and organized webpage structure.
- Implementing a task input form.
- Creating a container for displaying tasks.
- Defining a reusable task template.
- Establishing the selectors required for JavaScript integration.
- Applying basic accessibility practices.

This HTML structure provides the foundation for the next development stages, where CSS will handle the visual design and JavaScript will implement the application's functionality.