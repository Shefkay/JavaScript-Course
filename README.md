# Complete JavaScript Trainng: Frontend to Backend #
I'll be your software engineering instructor throughout this journey. We'll approach this as a professional software development training programme, not just a series of JavaScript tutorials.

My goal is to take you from knowing little or nothing about JavaScript to being able to build, understand, debug, and deploy real-world web applications.

**One important rule:** We won't just learn syntax and move on. Every important concept will have:
1. A simple explanation.
2. Practical code examples.
3. Exercises for you to solve.
4. A real-world application.
5. A connection to the project we're building.

## 1. Your JavaScript learning roadmap ##
We'll divide the training into five stages.
### Stage 1 – JavaScript fundamentals ###
Start here

Learn the language before using it to build applications.
- What JavaScript is and how it works
- Variables: let, const, var
- Data types and operators
- Strings and numbers
- Conditions: if, else, switch
- Loops: for, while
- Functions and scope
- Arrays and objects
- Array methods: map, filter, find, forEach
- Error handling
- ES6+ features

### Stage 2 – Frontend JavaScript ###
Make websites interactive and dynamic.
- DOM manipulation
- Selecting HTML elements
- Events and event listeners
- Form validation
- Creating and deleting HTML elements
- JavaScript with HTML and CSS
- Local Storage and Session Storage
- JSON
- Fetch API
- Promises and async/await

### Stage 3 – Backend JavaScript ###
Build the server side of applications.
- Introduction to Node.js
- npm and packages
- Modules and imports
- Express.js
- HTTP methods and status codes
- REST APIs
- Middleware
- Routing and controllers
- Authentication and authorization
- Password hashing
- Error handling

### Stage 4 – Databases and full-stack development ###
- Database fundamentals
- MongoDB or PostgreSQL
- CRUD operations
- Connecting Node.js to a database
- Frontend-to-backend communication
- User registration and login
- JWT authentication
- Security and validation

### Stage 5 – Real-world development and deployment ###
- Git and GitHub
- Environment variables
- Testing and debugging
- Deployment
- Hosting frontend and backend
- Production best practices
- Building a professional portfolio

## 2. Projects we will build ##
We will learn by building applications that solve actual problems.

**Project 1: Task Manager**

Beginner
- Add, edit and delete tasks.
- Mark tasks as completed.
- Save tasks in Local Storage.
- Filter and search tasks.

*Technologies: HTML, CSS, JavaScript.*

**Project 2: Student Management System**

Intermediate
- Register students.
- Edit student information.
- Manage student records.
- Search and filter students.

*Technologies: JavaScript, Node.js, Express, database.*

**Project 3: Learning Management System**

Advanced
- Student and instructor accounts.
- Course management.
- Student enrollment.
- Assignments and submissions.
- Authentication and dashboards.

*Technologies: JavaScript, Node.js, Express, database.*

Our main project will be the Student Management System, which we'll develop from a simple frontend application into a full-stack application with a real backend and database.

## 3. Lesson 1: Introduction to JavaScript ##

### What is JavaScript ###
JavaScript is a programming language used to make websites interactive and dynamic.

Think of the three major frontend technologies this way:

- Technology              - Responsibility
- HTML                    - Structure of a website
- CSS                     - Appearance and design
- JavaScript              - Behaviour and functionality

For example, imagine a website with a button that says "Click Me".
- HTML create the button.
- CSS makes it beautiful.
- JavaScript makes something happen when someone clikcs it.

### Where does JavaScript run? ###
JavaScript runs in two major environment:

**1. Brower (Frontend)**

JavaScript runs inside browsers such as Chrome, Firefox and Edge.

It handles:
* Button clikes.
* Form submissions.
* Animations.
* Interactive dashboards.
* Communicating with backend APIs.

**2. Node.js (Backend)**

Node.js allows JavaScript to run outside the browser, particularly on servers.

It handles:
* User registration.
* Login systems.
* Database operations.
* API development.
* Business logic.
* File processing.

This means you can use JavaScript to build both frontend and backend applicatins.

## 4. Your first JavaScript code ##
Before installing anything, let's use your Chrome browser

**Step 1: Open the JavaScript console.**
1. Open Google Chrome.
2. Press `F12` on your keyboard.
3. Click the console tab.
4. You will see a place where you can type JavaScript.

Now type:
```JavaScript
console.log("Hello World");
```
Press Enter.

Expected result:
```Plain text
Hello World
```

Congratulationa! You've executed your first JavaScript instruction.

**Understanding console.log()**
`console.log()` is used to display information in the browser console.

Example:
```JavaScript
console.log("My name is a Software Developer");
console.log(100);
console.log(20 + 30);
```
Output:
```Plain text
My name is a Software Developer
100
50
```
Notice something important: JavaScript can display text, numbers and the result of calculations.

## 5. Variables in JavaScript ##
A variable is a container used to store information.

Imagine a studnet record:
* Student name
* Student age
* Course
* School

We can store these details using JavaScript variables.
There are three ways to declare variable:

``` JavaScript
var name = "John";
let age = 25;
const course = "Software Engineering";
```

Let's understand each one.

Keyword        :          Meaning
* `var`        :      * Older way of declaring variable
* `let`        :       * Declares a variable whose value can change
* `const`      :      * Declares a variable that cannot be reassigned

My recommendation: use `const` by default and `let` when you need to reassign a variable. We'll mostly avoid `var`.

Examples:
```JavaScript
let studentName = 'John';
studentName = 'Peter';
console.log(studentName);
```
Output:
``` Plain text
Peter
```
Why did it display Peter? Because we changed the values stored in `studentName`.

Now try:
```JavaScript
const country = 'Nigeria';
country = 'Ghana';
console.log(country);
```
This produces an error because a `const` variable cannot be reassigned.

## 6. JavaScript data types ##
JavaScript has different types of data.

**Data type**    **Example**

String          `"John"`

Number          `25`, `50.5`

Boolean         `true`, `false`

Undefined       `undefined`

Null             `null`

Object            `{name: "John"}`

Array             `["John", "Peter"]`

Example:
```JavaScript
const name = "John";
const age = 25;
const isStudent = true;
const skills  = ["HTML", "CSS", "JavaScript"];

console.log(typeof name);
console.log(typeof age);
console.log(typeof isStudent);
console.log(typeof skills);
```

The `typeof` operator tells us the type of a value.

Notice that arrays return `"object"` when using `typeof`. We'll learn why later.


## 7. Practical exercise - Your first assignment ##
Now I want you to write some code yourself. Don't just copy my examples.

Imagine you're developing a student registration system.

Create the following variables:
```JavaScript
const studentName = "Your Name";
let studentAge = 20;
const studentCourse = "Software Engineering";
let isRegistered = true;
```
Now display them using `console.log()`.

Your output should look something like this:
```Plain text
Student Name: Your Name
Age: 20
Course: Software Engineering
Registered: true
```
**Additional challenge**
1. Change the student's age to 22.
2. Change the registration status to `false`.
3. Display the updated information.
4. Use `typeof` to check the data type of each variable.

## 8. Prepare your development environment ##

We'll eventually need:
- **Visual Studio Code:** Our code editor
- **Google Chrome:** For testing frontend applications.
- **Node.js:** For running JavaScript on the backend.
- **Git and GitHub:** For version control and storing projects.

You can get them here:

* [Download Visual Studio Code](https://code.visualstudio.com/download)
* [Download Node.js](https://nodejs.org/en/download)
* [Download Git](https://git-scm.com/install/windows)

We'll configure everything together when we reach that stage.