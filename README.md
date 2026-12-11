# ExpenseTrack

![Platform](https://img.shields.io/badge/platform-Android-green)
![Language](https://img.shields.io/badge/language-Java-orange)
![Version](https://img.shields.io/badge/version-3.0-blue)

ExpenseTrack is an Android budget app for COM 437. It helps students and young workers record their daily spending and see how much of a monthly budget is left.

## About the App

The user sets a monthly budget and adds each expense with a category. The app then works out the total spent and the amount remaining. Many people lose track of small daily costs such as food, bus fare and airtime, and ExpenseTrack gives them a quick way to log each one and see where their money is going.

## Screens

| Screen | Purpose |
|---|---|
| Home | Shows the budget summary and recent expenses |
| Add Expense | Form for entering a new expense |
| History | Lists past expenses grouped by date |
| Budget | Sets the monthly limit and shows spending by category |

The screens are linked with Intents, and a bottom navigation bar lets the user move between Home, History and Budget.

## Data Storage

- **SharedPreferences** stores the monthly budget.
- **SQLite** stores the expenses.

All data stays on the phone, so the app works without an internet connection.

## Tools

- Android Studio
- Java
- Justinmind (wireframes)
- GitHub

## Changes in Version 3.0

Version 3.0 improves the usability of the Home screen with two changes.

### 1. Budget progress bar

A bar on the Home screen shows how much of the monthly budget has been used.

- Green below 80% of the budget
- Orange from 80% to 100%
- Red when the budget is passed

### 2. Budget alerts

A short message appears when the Home screen loads.

- At 80% of the budget: a warning that 80% has been used
- At 100% or more: a message that the monthly budget has been passed

Both changes use the budget and total spent values the app already calculates. No new data is stored, and the other three screens are unchanged.

## Version Changelog

| Version | Date | Changes | Status |
|---|---|---|---|
| 1.0 | Nov 15, 2026 | Initial outline and build: four screens, Intents and bottom navigation, local storage | Complete |
| 2.0 | Nov 22, 2026 | No app changes, outline carried forward | Complete |
| 3.0 | Dec 27, 2026 | Budget progress bar and budget alerts added to the Home screen | Current |
| Final | Final week (Module 8) | One further usability change, then final program, README and wiki finalized | Planned |

## Planned Improvements

The final week will add one further usability change, such as input checks on the Add Expense screen. Spending charts, CSV export and optional cloud backup remain possible if time allows.

## Documentation

- [Project wiki](https://github.com/christiancollins96/ExpenseTrack/wiki)
- [Project Outline: Update ](https://github.com/christiancollins96/ExpenseTrack/wiki/Project-Outline-Update)
