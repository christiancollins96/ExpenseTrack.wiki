# ExpenseTrack Project Outline

* **Student name**Christian Collins
* **Course** Mobile App Development
* **Project** ExpenseTrack, an Android expense and budget app

---

## I. Project Description

### A. Overview
1. ExpenseTrack is an Android app for logging daily spending.
2. The app shows the user how much of a monthly budget is left.

### B. Target Users
1. Students.
2. Young workers.

### C. Purpose
1. The app gives users a simple way to record what they spend each day.
2. The app helps users stay aware of their monthly budget.

### D. Tools Used
1. Android Studio for building the app.
2. Java as the programming language.
3. Justinmind for the wireframes.
4. GitHub for the README and the Wiki.

---

## II. Problem Addressing

### A. The Need
1. Many students and young workers spend small amounts every day.
2. Without a record, it is hard to know how much of the monthly budget remains.

### B. How ExpenseTrack Responds
1. The Add Expense screen lets the user record spending as it happens.
2. The History screen keeps a list of past expenses.
3. The Budget screen lets the user manage the monthly budget.
4. The app shows how much of the budget is left.

---

## III. Platform

### A. Operating System
1. Android.

### B. Development Environment
1. Android Studio.
2. Java.

### C. Design and Planning Tools
1. Wireframes were sketched by hand first.
2. The sketches were then rebuilt in Justinmind.

### D. Documentation and Version Control
1. GitHub holds the project files.
2. The README holds the outline.
3. The Wiki publishes the same outline.

---

## IV. Front End and Back End Support

### A. Front End
1. The app has four screens, which are Home, Add Expense, History and Budget.
2. Intents connect the screens to each other.
3. A bottom navigation bar lets the user move between the screens.

### B. Back End
1. The app does not use a server.
2. Data is stored on the phone.
3. SharedPreferences stores the budget.
4. SQLite stores the expenses.
5. The app works offline because all data stays on the device.

### C. Planned Back End Growth
1. Optional cloud backup is listed as a future improvement.

---

## V. Functionality

### A. Home
1. Home is the main screen of the app.
2. The bottom navigation bar connects Home to the other three screens.

### B. Add Expense
1. The user records a daily expense.
2. The expense is saved in the SQLite database.

### C. History
1. The user views the expenses that have been saved.
2. The records come from the SQLite database.

### D. Budget
1. The user sets and views the monthly budget.
2. The budget is saved with SharedPreferences.
3. The app uses the budget to show how much is left.

### E. Navigation
1. Intents move the user from one screen to another.
2. The bottom navigation bar stays available across the screens.

### F. Future Improvements
1. Spending charts.
2. Budget alerts.
3. CSV export.
4. Optional cloud backup.

---

## VI. Design (Wireframes)

### A. Design Process
1. Each screen was sketched by hand first.
2. The sketches were rebuilt as digital wireframes in Justinmind.

### B. Wireframes

**1. Home**

<img width="384" height="680" alt="Home@1x (1)" src="https://github.com/user-attachments/assets/3b34a90a-2564-4f7e-8b70-2dd581838662" />

**2. Add Expense**

<img width="384" height="680" alt="Add expense@1x (2)" src="https://github.com/user-attachments/assets/c0e1fbd2-b6e9-4a07-b1e1-7d5c81a54601" />

**3. History**

<img width="384" height="680" alt="History@1x (1)" src="https://github.com/user-attachments/assets/2c50c9ac-0a20-4c61-84a2-1fe49ac56353" />

**4. Budget**

<img width="384" height="680" alt="Budget@1x (1)" src="https://github.com/user-attachments/assets/142e7698-87ec-4d37-81d2-0086a99490e6" />

### C. Navigation Design
1. The bottom navigation bar appears on the screens so the user can move around easily.

---

## VII. Project Links

1. [GitHub Wiki](https://github.com/christiancollins96/ExpenseTrack/wiki)
2. [GitHub Repository](https://github.com/christiancollins96/ExpenseTrack)