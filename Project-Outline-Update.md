# ExpenseTrack Project Outline: Update 3 (Version 3.0)

## Project Overview
ExpenseTrack is an Android app that helps students and young workers record their daily spending and see how much of a monthly budget is left. The user sets a monthly budget and adds each expense with a category. The app then works out the total spent and the amount remaining. It is built with Android Studio, Java, Justinmind and GitHub.

## App Structure
The app has four screens. Home shows the budget summary and recent expenses. Add Expense is a form for a new expense. History lists past expenses by date. Budget lets the user set the monthly limit and view spending by category. The screens are linked with Intents and a bottom navigation bar. The budget is stored in SharedPreferences and expenses are stored in SQLite, so the app works offline.

## Changes in This Version
Version 3.0 makes two changes to the Home screen to improve usability.

1. **Budget progress bar.** A bar shows how much of the monthly budget has been used and changes color as spending nears the limit.
2. **Budget alerts.** A message appears when spending reaches 80% of the budget and again when the budget is passed.

Both changes use the budget and total spent values the app already calculates. No new data is stored, and the database and the other three screens are unchanged.

## Why These Changes Were Made
In Version 1.0 the Home screen showed the amount spent and the amount remaining as numbers. The user had to read them and judge the risk alone, and nothing warned them as the limit came close. Nielsen (n.d.) lists visibility of system status as a core usability principle, which means a system should keep users informed through timely feedback. The progress bar shows the status all the time. The alert gives feedback at the moments that matter most. Together they let the user see spending approach the limit and be warned before overspending.

## Change 1. Budget Progress Bar
A horizontal bar on the Home screen shows the share of the budget already spent. It is green below 80%, orange from 80% to 100%, and red when the budget is passed. Android Developers (n.d.-a) describes the ProgressBar widget as a way to show how far something has moved toward a limit, and here the limit is the monthly budget. The value is capped at 100 so the bar never overflows when the user overspends.

Layout (activity_home.xml)
```xml
<ProgressBar
    android:id="@+id/budgetProgress"
    style="?android:attr/progressBarStyleHorizontal"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:max="100" />
```

Java (HomeActivity.java)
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

## Change 2. Budget Alerts
Each time the Home screen loads, the app compares the total spent with the budget. At 80% or more it shows a warning, and at 100% or more it shows an over budget message. Android Developers (n.d.-b) explains that a Toast shows a short message without taking over the screen, which suits a warning the user can read and move on from. The check runs in `onResume()`, so it updates each time the user returns to Home after adding an expense.

Java (HomeActivity.java)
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

## Version Changelog

| Version | Date | Changes | Status |
|---|---|---|---|
| 1.0 | Nov 15, 2026 | Initial outline and build: four screens, Intents and bottom navigation, local storage | Complete |
| 2.0 | Nov 22, 2026 | No app changes, outline carried forward | Complete |
| 3.0 | Dec 27, 2026 | Budget progress bar and budget alerts added to the Home screen | Current |
| 4.0 | Before Module 8 | One further usability change, such as input checks on Add Expense | Planned |
| Final | Module 8 | Final program, README and wiki finalized | Planned |

## Planned Improvements
Version 4.0 will add one further usability change before the final program. Spending charts, CSV export and optional cloud backup remain possible for later versions if time allows.

## GitHub
Repository: https://github.com/christiancollins96/ExpenseTrack

The Version 3.0 code and the updated README are in the repository, and the README describes the same changes as this page.

## References
Android Developers. (n.d.-a). *ProgressBar*. Google. https://developer.android.com/reference/android/widget/ProgressBar

Android Developers. (n.d.-b). *Toasts overview*. Google. https://developer.android.com/guide/topics/ui/notifiers/toasts

Nielsen, J. (n.d.). *10 usability heuristics for user interface design*. Nielsen Norman Group. https://www.nngroup.com/articles/ten-usability-heuristics/