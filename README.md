# ExpenseTrack Project Outline, Update 3 (Version 3.0)

## 1. Project Overview
ExpenseTrack is an Android app that helps students and young workers record their daily spending and see how much of a monthly budget is left. The user sets a monthly budget and adds each expense with a category. The app then works out the total spent and the amount remaining. It is built with Android Studio, Java, Justinmind and GitHub.

## 2. The Problem
Many people lose track of small daily costs such as food, bus fare and airtime. Each cost seems minor, but together they can use up a budget before the month ends. Version 1.0 showed the user the numbers, yet the user still had to read them and judge the risk alone. Nothing in the app reacted as spending moved closer to the limit. Version 3.0 addresses that gap.

## 3. Target Users
The app is for students managing an allowance, young workers on a fixed monthly salary, and anyone who wants a simple way to follow a budget. These users often check the app quickly between other tasks, so the Home screen needs to communicate the budget status at a glance.

## 4. App Structure
The app has four screens. Home shows the budget summary and recent expenses. Add Expense is a form for entering a new expense. History lists past expenses grouped by date. Budget lets the user set the monthly limit and view spending by category. The screens are connected with Intents, and a bottom navigation bar lets the user move between Home, History and Budget. The budget is stored in SharedPreferences and the expenses are stored in an SQLite database, so the app works without an internet connection.

## 5. Summary of Changes in Version 3.0
Version 3.0 makes two changes to the Home screen.

| Change | Screen | What the user sees | Purpose |
|---|---|---|---|
| Budget progress bar | Home | A bar that fills as spending grows and changes color near the limit | Shows the budget status at a glance |
| Budget alerts | Home | A short message at 80% of the budget and again when the budget is passed | Warns the user before and at the moment of overspending |

Both changes use the budget and total spent values that the app already calculates. No new data is stored. The database, the Add Expense screen, the History screen and the Budget screen are unchanged.

## 6. Research Background
Alenazi and Sas (2023) reviewed 45 top rated budgeting apps and found that 33 of them monitor expenses against a budget, while eight only track expenses. Their review also shows how apps signal overspending. Among the apps that use a single budget, seven show overspending in red. The authors argue that budgeting apps should support users in keeping their spending under control, and not only in recording it. ExpenseTrack Version 1.0 recorded spending and showed the remaining amount, so the two Version 3.0 changes move it closer to active monitoring.

Evidence on warning messages is encouraging. A working paper by Lee (n.d.) studied personalized overspending messages sent to more than 55,000 users of a money management app at a Canadian bank. People who received a message spent about 5.4% less on the next day than people who did not. The same study found that message recipients were less likely to log in to the app later. That result is a useful caution for ExpenseTrack, because alerts should help the user without making the app feel like a burden.

There is also a warning about how budget information is shown. Ghosh and Huang (2022) report that showing consumers the exact amount of money left in a budget can increase spending, because people may treat the remaining amount as money they are allowed to spend. Their suggestions include giving users less precise budget information. A progress bar fits this advice, because it shows the share of the budget used and not only a single number.

Usability guidance supports the same direction. Nielsen (n.d.) lists visibility of system status as a core principle, which means a system should keep users informed about what is happening through timely feedback. In Version 1.0 the user received no feedback about how close the limit was. The progress bar gives continuous feedback, and the alert gives feedback at the moments that matter most.

## 7. Change 1. Budget Progress Bar

### What it does
A horizontal bar on the Home screen shows how much of the monthly budget has been used. It is green below 80%, orange from 80% to 100%, and red when the budget is passed. The value is capped at 100 so the bar never overflows when the user overspends. If no budget has been set, the bar stays empty.

### Why it was designed this way
Android Developers (n.d.-a) describes the ProgressBar widget as a way to show how far something has moved toward a limit, and here the limit is the monthly budget. The color steps follow the idea in Alenazi and Sas (2023) that overspending is commonly shown in red, and the orange step gives an early signal before the limit is reached. Showing a percentage also follows the point made by Ghosh and Huang (2022) that precise remaining amounts can encourage spending.

### Layout (activity_home.xml)
```xml
<ProgressBar
    android:id="@+id/budgetProgress"
    style="?android:attr/progressBarStyleHorizontal"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:max="100" />
```

### Java (HomeActivity.java)
```java
ProgressBar bar = findViewById(R.id.budgetProgress);

if (budget > 0) {
    double used = spent / budget;
    bar.setProgress((int) Math.min(100, used * 100));

    int color;
    if (used >= 1.0) {
        color = Color.RED;
    } else if (used >= 0.8) {
        color = Color.rgb(255, 165, 0);
    } else {
        color = Color.rgb(46, 125, 50);
    }
    bar.setProgressTintList(ColorStateList.valueOf(color));
} else {
    bar.setProgress(0);
}
```

## 8. Change 2. Budget Alerts

### What it does
Each time the Home screen loads, the app compares the total spent with the budget. At 80% or more it shows a warning that 80% of the budget has been used. At 100% or more it shows a message that the monthly budget has been passed.

### Why it was designed this way
Android Developers (n.d.-b) explains that a Toast shows a short message without taking over the screen. That suits a warning that the user can read and then carry on. Lee (n.d.) found that overspending messages were linked to lower spending on the next day, which supports using a message at the point of risk. The 80% step gives the user room to change behavior before the budget is gone. The check runs when the Home screen loads, so it updates each time the user returns after adding an expense.

### Java (HomeActivity.java)
```java
if (budget > 0) {
    double used = spent / budget;
    if (used >= 1.0) {
        Toast.makeText(this, "You are over your monthly budget",
                Toast.LENGTH_LONG).show();
    } else if (used >= 0.8) {
        Toast.makeText(this, "You have used 80% of your budget",
                Toast.LENGTH_LONG).show();
    }
}
```

### Imports
```java
import android.content.res.ColorStateList;
import android.graphics.Color;
import android.widget.ProgressBar;
import android.widget.Toast;
```

## 9. How the Two Changes Work Together
Take a user with a budget of 100. After spending 30, the bar is green and no message appears. After spending 85, the bar turns orange and the warning appears. After spending 105, the bar is red and full, and the over budget message appears. The bar tells the user where they stand at any time, and the alert interrupts only when the situation needs attention.

## 10. Test Plan
The tests use a small budget so that each stage can be reached quickly.

| Test | Budget | Spent | Expected result |
|---|---|---|---|
| No budget set | 0 | 0 | Bar empty and no alert |
| Low spending | 100 | 30 | Green bar at 30% and no alert |
| Near the limit | 100 | 85 | Orange bar at 85% and the 80% warning |
| Exactly at the limit | 100 | 100 | Red bar full and the over budget message |
| Over the limit | 100 | 140 | Red bar stays at 100% and the over budget message |
| Adding an expense | 100 | 70, then 90 | Bar and alert update when the user returns to Home |

## 11. Limitations and Design Considerations
The alert appears each time the Home screen loads while spending is above 80%, so a user may see it more than once in a session. It also disappears after a few seconds, so a user who looks away could miss it. Lee (n.d.) found that messages can reduce later logins, so the number of alerts should stay low. The Home screen still shows the exact amount remaining, which Ghosh and Huang (2022) suggest can encourage spending. A later version could test showing only ranges. These points are recorded here so that the final week can address the most important one.

## 12. Version Changelog

| Version | Date | Changes | Status |
|---|---|---|---|
| 1.0 | Nov 15, 2026 | Initial outline and build with four screens, Intents and bottom navigation, and local storage | Complete |
| 2.0 | Nov 22, 2026 | No app changes, outline carried forward | Complete |
| 3.0 | Dec 27, 2026 | Budget progress bar and budget alerts added to the Home screen | Current |
| Final | Final week (Module 8) | One further usability change, then final program, README and wiki finalized | Planned |

## 13. Planned Improvements
The final week will add one further usability change, such as input checks on the Add Expense screen so that empty or zero amounts are rejected with a clear message. It will also address the limitations in Section 11 where time allows. Spending charts, CSV export and optional cloud backup remain possible later additions.

## 14. GitHub
Repository: https://github.com/christiancollins96/ExpenseTrack

The Version 3.0 code and the updated README are in the repository, and the README describes the same changes as this page.

## References
Alenazi, M., & Sas, C. (2023). *Evaluating budgeting apps: Limited support for budgeting compared to tracking*. BCS Learning and Development Ltd. https://eprints.lancs.ac.uk/200745/

Android Developers. (n.d.-a). *ProgressBar*. Google. https://developer.android.com/reference/android/widget/ProgressBar

Android Developers. (n.d.-b). *Toasts overview*. Google. https://developer.android.com/guide/topics/ui/notifiers/toasts

Ghosh, A. P., & Huang, L. (2022). *Dynamic budget monitoring: When access to budget feedback leads to increase in spending* [Working paper]. Think Forward Initiative. https://cepr.org/system/files/2022-08/Dynamic%20Budget%20Monitoring%20-%20When%20Access%20to%20Budget%20Feedback%20Leads%20to%20Increase%20in%20Spending%20-%20Anastasiya%20Pocheptsova%20Ghosh%20&%20Liang%20Huang.pdf

Lee, S. K. (n.d.). *Fintech nudges: Overspending messages and personal finance management* [Working paper]. NYU Stern School of Business. https://www.stern.nyu.edu/experience-stern/about/departments-centers-initiatives/centers-of-research/fubon-center-technology-business-and-innovation/research/research-papers/doctoral-fellow-research/fintech-nudges

Nielsen, J. (n.d.). *10 usability heuristics for user interface design*. Nielsen Norman Group. https://www.nngroup.com/articles/ten-usability-heuristics/
