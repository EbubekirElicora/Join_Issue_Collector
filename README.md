<div align="center">

# Join Issue Collector

**A responsive task and issue management application inspired by the Kanban methodology.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Realtime%20Database-DD2C00?style=flat&logo=firebase&logoColor=white)
![REST API](https://img.shields.io/badge/REST%20API-005571?style=flat)
![Responsive](https://img.shields.io/badge/Design-Responsive-2A9D8F?style=flat)

[🌐 Live Demo](https://ebubekir-elicora.de/Projekt_Join_Issue_Collector_Ebubekir_Elicora/html/log_in.html)
&nbsp;&nbsp;•&nbsp;&nbsp;
[📂 Repository](https://github.com/EbubekirElicora/Join_Issue_Collector)

</div>

---

## Overview

Join Issue Collector is a browser-based project-management application for creating, organizing and tracking tasks across a visual Kanban board.

The project was developed with **vanilla JavaScript, HTML and CSS** and uses the **Firebase Realtime Database REST API** for persistent users, contacts and tasks. It provides a multi-page application experience with registration, login, guest access, a summary dashboard, contact management, task creation and a responsive drag-and-drop board.

The project demonstrates practical frontend development without a JavaScript framework, including asynchronous data requests, DOM manipulation, form validation, state handling, dynamic templates and responsive user interfaces.

---

## Main Features

### Authentication and user access

- User registration with form validation
- Duplicate-email validation before registration
- Password confirmation and minimum-strength checks
- Privacy-policy acceptance during sign-up
- Login with stored user credentials
- Guest login without creating an account
- User name and initials stored in `localStorage`
- Time-based personal greeting on the summary dashboard
- Password visibility controls
- Login and registration feedback messages

### Summary dashboard

- Number of tasks in the board
- Number of tasks in **To Do**
- Number of tasks in **In Progress**
- Number of tasks in **Await Feedback**
- Number of completed tasks
- Number of urgent tasks
- Automatic calculation of the next upcoming deadline
- Responsive greeting for registered and guest users

### Kanban board

The board organizes tasks into four workflow stages:

- **To Do**
- **In Progress**
- **Await Feedback**
- **Done**

Board functionality includes:

- Loading tasks dynamically from Firebase
- Dragging and dropping tasks between columns
- Persisting stage changes in the database
- Highlighting active drop areas
- Searching tasks by title or description
- Empty-state messages for columns without matching tasks
- Opening task details in an overlay
- Creating tasks directly from the board
- Responsive interactions for desktop and mobile devices

### Task management

Tasks can contain:

- Title
- Description
- Due date
- Priority
- Category
- Assigned contacts
- Subtasks
- Current workflow stage

Task-related features include:

- Required-field validation
- Priority selection: urgent, medium or low
- Categories such as technical task and user story
- Assignment of one or more contacts
- Initials-based contact indicators
- Subtask creation and completion tracking
- Success feedback after task creation
- Automatic redirect to the board after saving
- Editing and deleting existing tasks

### Contact management

- Load contacts from Firebase
- Create new contacts
- Display contacts with generated initials and colors
- Show detailed contact information
- Edit contact name, email and phone number
- Delete existing contacts
- Validate required fields and email format
- Validate phone-number input
- Assign contacts to tasks
- Responsive contact overlays and mobile controls

### Legal and informational pages

- Privacy Policy
- Legal Notice
- Help content
- Dedicated navigation and responsive layouts

---

## Tech Stack

### Frontend

- HTML5
- CSS3
- Vanilla JavaScript (ES6+)
- Responsive layouts with media queries

### Data and browser APIs

- Firebase Realtime Database
- Firebase REST endpoints
- Fetch API
- Async/await
- Local Storage API
- HTML Drag and Drop API
- DOMParser
- Dynamic script loading

### Development workflow

- Git
- GitHub
- Visual Studio Code
- Browser Developer Tools

---

## Application Architecture

The application separates major responsibilities across dedicated HTML, JavaScript and CSS files.

```text
Join_Issue_Collector/
├── assets/
│   ├── icons/                  # Interface and navigation icons
│   └── img/                    # Logos and application images
├── html/
│   ├── log_in.html             # Login and guest access
│   ├── sign_up.html            # User registration
│   ├── summary.html            # Task metrics dashboard
│   ├── board.html              # Kanban task board
│   ├── addTask.html            # Task creation form
│   ├── contacts.html           # Contact management
│   ├── help.html               # Help page
│   ├── privacypolicy.html      # Privacy information
│   └── legalnotice.html        # Legal notice
├── js/
│   ├── firebase.js             # Reusable database requests
│   ├── log_in.js               # Login and guest-session logic
│   ├── signUp.js               # Registration and validation
│   ├── summary.js              # Dashboard calculations
│   ├── board.js                # Board state and drag and drop
│   ├── board_script.js         # Board form and contact helpers
│   ├── addTask.js              # Task creation and persistence
│   ├── contactMain.js          # Contact data handling
│   ├── contactUI.js            # Contact views and validation
│   └── utility.js              # Shared helper functions
├── mobileResponsive/           # Mobile-specific styles
├── styles/                     # Page and component styles
├── Templates/                  # Reusable header and sidebar markup
├── script.js                   # Shared task logic
├── style.css                   # Shared global styling
└── README.md                   # Project documentation
```

---

## Data Flow

### Firebase communication

The project communicates with Firebase through REST requests. Shared helper functions support the primary data operations:

```javascript
loadData(path);
postData(path, data);
updateData(path, data);
deleteData(path);
```

These functions use the following HTTP methods:

| Operation | HTTP method | Purpose |
|---|---:|---|
| Load | `GET` | Retrieve users, contacts or tasks |
| Create | `POST` | Add new database records |
| Update | `PUT` | Replace or update existing records |
| Delete | `DELETE` | Remove records |

### Task workflow

```text
Create task
    ↓
Validate form data
    ↓
Save task to Firebase
    ↓
Load tasks into the board
    ↓
Render task in its current stage
    ↓
Move task through drag and drop
    ↓
Persist the new stage in Firebase
```

### User workflow

```text
Register or use guest login
    ↓
Open summary dashboard
    ↓
Review task metrics and deadlines
    ↓
Create contacts and tasks
    ↓
Organize tasks on the Kanban board
    ↓
Track progress until completion
```

---

## Task Data Model

A task can be represented by data similar to the following structure:

```javascript
{
  title: "Implement login validation",
  description: "Validate user credentials and show feedback",
  dueDate: "2026-08-15",
  priority: "urgent",
  category: "Technical Task",
  stage: "todo",
  assignedContacts: [
    {
      name: "Example User",
      initials: "EU",
      color: "#2A9D8F"
    }
  ],
  subtasks: {
    0: {
      title: "Validate email",
      completed: true
    },
    1: {
      title: "Validate password",
      completed: false
    }
  }
}
```

---

## Form Validation

The project provides validation for several user inputs.

### Sign-up validation

- Required name, email and password fields
- Valid email-address format
- Duplicate-email detection
- Minimum password length
- At least one uppercase character
- Matching password confirmation
- Privacy-policy acceptance

### Contact validation

- Required name
- Required and correctly formatted email address
- Required numeric phone number
- Inline validation feedback

### Task validation

- Required title
- Required due date
- Required category
- Priority handling
- Selected-contact processing
- Subtask processing

---

## Getting Started

### Requirements

No package manager or build process is required.

You need:

- A modern web browser
- Internet access for Firebase requests
- A local development server such as the Visual Studio Code Live Server extension

### Clone the repository

```bash
git clone https://github.com/EbubekirElicora/Join_Issue_Collector.git
cd Join_Issue_Collector
```

### Run locally

1. Open the project folder in Visual Studio Code.
2. Open `html/log_in.html`.
3. Select **Open with Live Server**.
4. Register a new user or continue with **Guest Log in**.

Opening the files through a local server is recommended because the application dynamically loads HTML and JavaScript resources.

---

## Usage

1. Register an account or use the guest login.
2. Review the task statistics on the summary dashboard.
3. Create contacts that can be assigned to tasks.
4. Create a task with a title, deadline, priority and category.
5. Add contacts and subtasks when required.
6. Open the board to review all active tasks.
7. Drag tasks between workflow stages.
8. Search the board by task title or description.
9. Edit or delete tasks and contacts when necessary.

---

## Responsive Design

The project contains dedicated responsive styles for its main application areas, including:

- Login and sign-up
- Header and sidebar navigation
- Summary dashboard
- Task creation
- Kanban board
- Contacts
- Help and legal pages

The layouts adapt navigation, overlays, columns, forms and task cards for tablet and mobile displays.

---

## Error Handling

Database operations are wrapped in `try...catch` blocks and verify HTTP responses before processing JSON data.

The project currently handles errors through:

- Console error messages
- Inline form-validation messages
- Login feedback
- Success and error toasts
- Fallback states when data cannot be loaded

---

## Learning Goals

This project was developed to practise and demonstrate:

- Building a larger frontend application without a framework
- Structuring JavaScript across multiple modules
- Working with the Fetch API and asynchronous functions
- Integrating a Firebase Realtime Database through REST
- Performing CRUD operations
- Implementing drag-and-drop task workflows
- Managing application state in the browser
- Creating reusable HTML templates
- Building dynamic overlays and forms
- Validating user input
- Creating responsive desktop and mobile interfaces
- Using local storage for session-related information

---

## Security Notice

This application is an educational frontend project and is **not intended for production use**.

The current authentication logic is implemented on the client side and user credentials are handled through the Firebase database. A production application should instead use:

- Firebase Authentication or another dedicated identity provider
- Proper password hashing and secure server-side validation
- Protected database rules
- Environment-based configuration
- Authorization checks for every protected operation
- Secure session or token management

Do not use real passwords or sensitive personal data when testing this project.

---

## Possible Future Improvements

- Replace client-side credential handling with Firebase Authentication
- Add protected routes and reliable session expiration
- Centralize Firebase configuration in one module
- Add role-based permissions
- Add task comments and activity history
- Add file attachments
- Add labels and custom issue types
- Add filtering by priority, category, assignee and due date
- Add sorting and pagination
- Add optimistic UI updates
- Add offline caching
- Improve accessibility and keyboard navigation
- Add automated unit and integration tests
- Add CI checks with GitHub Actions
- Add reusable Web Components or migrate to Angular

---

## Disclaimer

This project was created for educational and portfolio purposes. It is an independent implementation inspired by common Kanban project-management workflows and is not affiliated with or endorsed by any commercial project-management platform.

---

## Author

**Ebubekir Elicora**

[GitHub](https://github.com/EbubekirElicora) · [Portfolio](https://ebubekir-elicora.de/) · [LinkedIn](https://www.linkedin.com/in/ebubekir-eli%C3%A7ora-a27b47392/)
