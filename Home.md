Welcome to the ExpenseTrack wiki!
# ExpenseTrack
## About the App
ExpenseTrack is an Android app that helps students and young workers record their daily spending and see how much of their monthly budget is left. The user sets a monthly budget, adds each expense with a category, and the app works out the total spent and the amount remaining.
## The Problem
Many people lose track of small daily costs such as food, bus fare, and airtime. Each one seems minor, but together they add up, and people often run out of money before the end of the month without knowing where it went. ExpenseTrack gives users a quick way to log each expense and a clear picture of their spending.
## Target Users
The app is for students managing an allowance or part time income, young workers on a fixed monthly salary, and anyone who wants a simple way to follow a budget.
## Main Features
Users can set a monthly budget and add an expense with its amount, category, date, and a short note. The Home screen shows the budget, the amount spent, and the amount remaining. Users can also view past expenses grouped by date and see spending totals for each category.
## Screens
The app has four main screens. The Home screen shows the budget summary and recent expenses, with a plus button to add an expense. The Add Expense screen is a form for entering a new expense. The History screen lists past expenses grouped by date. The Budget screen lets the user set the monthly budget and view spending by category. The screens are connected with Intents, and a bottom navigation bar lets the user move between Home, History, and Budget.
## How the App Uses Data
The app requests data when the user enters a budget and expenses. It stores the data on the phone, using SharedPreferences for the budget and an SQLite database for expenses, so it works without an internet connection. It then uses the data to produce a result by adding up expenses and subtracting the total from the budget to show the remaining balance and category totals.
## Wireframes
I first sketched the four screens by hand, then rebuilt them in Justinmind. 
### Justinmind wireframe
<img width="384" height="680" alt="Add expense@1x" src="https://github.com/user-attachments/assets/6f76e721-8a26-49f8-bc7a-9832a788aa1d" />
<img width="384" height="680" alt="Budget@1x" src="https://github.com/user-attachments/assets/fafff265-4d0f-4b78-a047-fa8653d9ca99" />
<img width="384" height="680" alt="History@1x" src="https://github.com/user-attachments/assets/48f93a0c-5da1-41ab-be9d-73ddd3681280" />
<img width="384" height="680" alt="Home@1x" src="https://github.com/user-attachments/assets/37253365-92fe-47b5-8b61-977a05b9bb39" />

## Tools
Android Studio, Java, Justinmind, and GitHub.
## Future Improvements
Later versions could include spending charts, alerts when spending gets close to the budget, exporting expenses to a CSV file, and optional cloud backup.