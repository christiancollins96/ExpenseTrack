# ExpenseTrack Project Outline

* **Student name** Christian Collins
* **Course** Mobile Application Development
* **Project** ExpenseTrack, an Android expense and budget app
* **Repository** [ExpenseTrack on GitHub](https://github.com/christiancollins96/ExpenseTrack)

---

## Table of Contents

1. [Project Description](#i-project-description)
2. [Problem Addressing](#ii-problem-addressing)
3. [Platform](#iii-platform)
4. [Front End and Back End Support](#iv-front-end-and-back-end-support)
5. [Functionality](#v-functionality)
6. [Design (Wireframes)](#vi-design-wireframes)
7. [Project Progress and Changelog](#vii-project-progress-and-changelog)
8. [Project Links](#viii-project-links)

---

## I. Project Description

### A. Overview
1. ExpenseTrack is an Android app that helps users log their daily spending.
2. The app also shows how much of a monthly budget is left.
3. The app keeps all of its data on the phone, so it works without an internet connection.

### B. Target Users
1. Students who manage a small monthly budget.
2. Young workers who want a simple way to watch their spending.

### C. Purpose and Goals
1. Give users a quick way to record each expense as it happens.
2. Let users review past spending in one place.
3. Help users stay aware of their monthly budget.
4. Keep the app simple enough to use every day.

### D. Scope of the App
1. The app has four screens, which are Home, Add Expense, History and Budget.
2. The screens are linked by Intents and a bottom navigation bar.
3. The app is built as a working project for the mobile app course and is documented on GitHub.

### E. Tools Used
1. Android Studio for building and testing the app.
2. Java as the programming language.
3. Justinmind for the wireframes.
4. GitHub for the README, the Wiki and project files.

---

## II. Problem Addressing

### A. The Need
1. Many students and young workers spend small amounts every day.
2. Small purchases are easy to forget, so the total spent in a month can be unclear.
3. Without a record, it is hard to know how much of the monthly budget remains.

### B. Why Existing Habits Fall Short
1. Remembering expenses is unreliable.
2. Writing expenses down by hand takes effort and is easy to skip.
3. A simple app on the phone is always at hand, so recording takes only a moment.

### C. How ExpenseTrack Responds
1. The Add Expense screen lets the user record spending right away.
2. The History screen keeps a list of past expenses so the user can look back.
3. The Budget screen lets the user set and manage the monthly budget.
4. The Home screen shows the budget and the amount left, along with a progress bar and budget alerts, so the user can adjust their spending.
5. Local storage keeps the data on the phone and available offline.

### D. Expected Benefit
1. Users gain a clearer picture of where their money goes.
2. Users can make spending choices with the remaining budget in view.

---

## III. Platform

### A. Operating System
1. The app is built for Android.
2. Android is widely used, so the app can reach many students and young workers.

### B. Development Environment
1. Android Studio is the main tool for writing, running and testing the app.
2. Java is used for the app logic and screen behavior.
3. The app is built, run and tested through Android Studio, which supports testing on an Android emulator or on a connected Android phone.

### C. Design and Planning Tools
1. Each screen was sketched by hand first to plan the layout.
2. The sketches were then rebuilt as digital wireframes in Justinmind.
3. Starting on paper made it easier to test ideas before building them in detail.

### D. Documentation and Version Control
1. GitHub holds the project files and the changelog history.
2. The README holds the project outline.
3. The Wiki publishes the same outline, together with the wireframe images, in a page that is easy to read.

---

## IV. Front End and Back End Support

### A. Front End
1. The front end is everything the user sees and touches.
2. The app has four screens, which are Home, Add Expense, History and Budget.
3. Intents connect the screens and move the user from one screen to the next.
4. A bottom navigation bar with the labels Home, Hist and Budg stays in view so the user can switch screens quickly.

### B. Back End
1. The app does not use a server or an online database.
2. All data is stored on the phone.
3. SharedPreferences stores the budget. It suits small pieces of saved information such as one budget value.
4. SQLite stores the expenses. It suits lists of records that grow over time and need to be read back in order.
5. Because the data stays on the device, the app works offline.

### C. How the Front End and Back End Work Together
1. When the user adds an expense, the Add Expense screen sends the entry to the SQLite database.
2. When the user opens History, the screen reads the saved expenses from SQLite.
3. When the user sets a budget, the Budget screen saves it with SharedPreferences.
4. The app reads the saved budget and the saved expenses to show how much is left.

### D. Planned Back End Growth
1. Optional cloud backup is listed as a future improvement.
2. Cloud backup would let users protect their data if they change or lose their phone.

---

## V. Functionality

### A. Home
1. Home is the main screen of the app and carries the title ExpenseTrack.
2. A summary box shows the monthly budget and the amount left.
3. A budget progress bar shows how much of the monthly budget has been used.
4. Budget alerts appear on the Home screen to warn the user about the budget.
5. A Recent list shows the latest expenses, each with its category and amount.
6. A round plus button at the lower right is for adding a new expense.
7. The bottom navigation bar connects Home to the other three screens.

### B. Add Expense
1. The user records a daily expense.
2. The screen has an Amount field, a Category dropdown, a Date field and a larger Note box.
3. A Save button stores the expense in the SQLite database.
4. The bottom navigation bar stays in view.

### C. History
1. The user views the expenses that have been saved.
2. Entries are grouped by day under headings such as Today and Yesterday.
3. The records come from the SQLite database.

### D. Budget
1. The user sets and views the monthly budget.
2. A Monthly amount field and a Save budget button store the budget with SharedPreferences.
3. The screen also lists the categories Food, Fare, Air and Rent, each with a box for an amount.
4. The app uses the saved budget to show how much is left on Home.

### E. Navigation
1. Intents move the user from one screen to another.
2. The bottom navigation bar stays available across the screens.
3. The user can reach any of the four screens with one tap.

### F. Data Storage
1. Budget data uses SharedPreferences.
2. Expense data uses SQLite.
3. Both stay on the phone, so the app works offline.

### G. Future Improvements
1. Spending charts to show spending patterns at a glance.
2. CSV export so the user can keep or share a copy of their expenses.
3. Optional cloud backup to protect saved data.

---

## VI. Design (Wireframes)

### A. Design Process
1. Each screen was sketched by hand first.
2. The sketches were rebuilt as digital wireframes in Justinmind.
3. The wireframes show the layout of each screen before and during development.

### B. Wireframes
The wireframes were first sketched by hand, then created using Justinmind.

**1. Home**

<img width="384" height="680" alt="Home@1x (1)" src="https://github.com/user-attachments/assets/3b34a90a-2564-4f7e-8b70-2dd581838662" />

Home shows the app title, a box with the budget and the amount left, and a Recent list of expenses. A round plus button sits at the lower right. The wireframe shows the original layout. Version 3.0 later added a budget progress bar and budget alerts to the Home screen.

**2. Add Expense**

<img width="384" height="680" alt="Add expense@1x (2)" src="https://github.com/user-attachments/assets/c0e1fbd2-b6e9-4a07-b1e1-7d5c81a54601" />

Add Expense places the Amount, Category, Date and Note fields in a single column. A Save button sits near the bottom of the screen.

**3. History**

<img width="384" height="680" alt="History@1x (1)" src="https://github.com/user-attachments/assets/2c50c9ac-0a20-4c61-84a2-1fe49ac56353" />

History lists saved expenses in boxes and groups them under day headings, with Today first and Yesterday next.

**4. Budget**

<img width="384" height="680" alt="Budget@1x (1)" src="https://github.com/user-attachments/assets/142e7698-87ec-4d37-81d2-0086a99490e6" />

Budget has a Monthly amount field with a Save budget button at the top. Below them, the categories Food, Fare, Air and Rent each have an amount box.

### C. Navigation Design
1. The bottom navigation bar appears on every screen with the labels Home, Hist and Budg.
2. The same layout pattern across screens helps users learn the app quickly.
3. Each screen has a title bar at the top, which tells the user where they are.

---

## VII. Project Progress and Changelog

| Version | Date | Changes | Status |
|---|---|---|---|
| 1.0 | Nov 15, 2026 | Initial outline and build with four screens, Intents and bottom navigation, and local storage | Complete |
| 2.0 | Nov 22, 2026 | No app changes, outline carried forward | Complete |
| 3.0 | Nov 27, 2026 | Budget progress bar and budget alerts added to the Home screen | Complete |

---

## VIII. Project Links

1. [GitHub Wiki](https://github.com/christiancollins96/ExpenseTrack/wiki)
2. [ExpenseTrack Project Outline Wiki page](https://github.com/christiancollins96/ExpenseTrack/wiki/ExpenseTrack-Project-Outline)
3. [GitHub Repository](https://github.com/christiancollins96/ExpenseTrack)
