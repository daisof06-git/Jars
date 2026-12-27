# Jars
#### Video Demo:  [Final Project - Jars](https://www.youtube.com/watch?v=7FCrDt4Ikio)
#### Description:
Jars is a budgeting app made with Python (Flask), SQLite, HTML, JavaScript and CSS. Users split their monthly income into savings and "jars", which are spending categories, and then compare that with their plan. Money added to the jars counts as money spent during the current month.  

## Data Analysis
Some questions the user can answer using this app: 
- How much of my income did I save this month? Savings rate = savings/income. 
- How much have I saved this year? The sum of this year's savings.  
- Which of my expenses takes the most of my income?  The jar with the largest spending this month. 
- How have my finances changed over time?  Monthly income, savings and jar spending on a line chart. 
- Am I spending more than I planned? Budget deviation: (actual − planned) / planned, across all jars, plus a bar chart for each jar.

All of these are shown on the Stats page (read below for a better description), so users can easily compare their plan with reality. 

**Limitations**: deleting a jar also deletes its history, which changes past trends and the current balance. The balance does not carry over to the next month, and the budget is a single plan that is not saved per month.

## Files

### app.py
This is the main Flask application. It configures server-side sessions, registers the currency filter and defines every route.

The `register`, `login` and `logout` routes manage access. User data is stored in a SQLite database and passwords are stored as hashes.

From the `settings` page, `change_pass` updates the password and `delete_acc` deletes the account, first deleting the user's budget, then their movements, and finally their jars and account. 

The `index` route shows the user's available balance, and with `actualjars` lets them document their monthly actual spending. 

`add_income` and `add_savings` update the user's income and savings. 

The `jars` route lets the user modify their jars (which represent their expense categories). `add` and `delete` are used for creating new jars or removing existing ones and their history. 

The `budget` route displays the plan. `budget_income`, `budget_savings` and `budget_jars` are all routes that let the user create and modify their budget, deciding what they would like to save and spend with the income they expect to have. 

The `stats` route displays the user's indicators, that let them compare their expectations with the reality, and analyze historical data, comparing information from different months. `jar_dist` shows the actual amount being spent for each of the user's jars, `budgetvsactual` compares actual and budgeted amounts, and `monthlytrends` groups income, savings and jar spending by month. 

### helpers.py
This file holds shared logic. `login_required` protects private routes and `usd` formats amounts as currency. `get_month_summary` adds up one month of movements and derives the balance, and `get_budget_summary` does the same for the plan.

The other functions turn those totals into indicators. `get_savings_rate` shows the share of this month's income that was saved. `get_budget_deviation` measures how far spending is above or below the plan, as a percentage. `get_top_jar` finds the jar with the largest spending this month, and `get_total_saved` adds up this year's savings.

### schema.sql and create_db.py
`schema.sql` defines four tables: `users`, `jars`, `movements` (what actually happened) and `budget` (what was planned). Constraints ensure that only jar records reference a jar. `create_db.py` runs this script to build `budget.db`.

### Template and HTML files
All of the HTML pages use `layout.html` as a template, using its colors and keeping the navbar to switch pages. The navbar is different if the user is logged in, displaying only login and register if they are not.    

`register.html` and `login.html` are the registration and login pages. 

`index.html` is the main page, which displays the actual expenses, showing the user's balance as a big jar, letting them add or subtract money from each jar and displaying all of them (including savings) in a box. 

`income.html` is a separate page where the user can enter their income and their actual savings. I added this apart from the index since I thought it easier for the user to separate these from their expenses.

In `jars.html`, the user creates and deletes their jars. After that, in `budget.html` they can plan their monthly spending, considering the already created jars. 

In `stats.html`, the user can visualize some indicators related to the current and past months, showing the monthly spending and comparing them to what was budgeted. I decided to use a doughnut chart to show the user's actual expenses, since it is easier to see how much each expense takes from the total expenses. I used bar graphs for comparing actual and budgeted amounts. For monthly trends, I preferred using line graphs, since they portray growths and drops in each category. Below this, I added an "Insights" box which sums up savings rate, budget deviation, top jar (the one that takes the largest share of the user's income) and the total saved for the current year. 

Finally, `settings.html` is used for changing the user's password and deleting their account. 

### Static
All the pages are linked to `styles.css`, to keep a shared color scheme in the whole app. I decided to use light colors, making a friendly and "cute" site for the user, since it's aimed at young people who are starting to make their own budgets. In addition, I designed the jar using the same ideas, and added it as `jar-empty.svg`, using the same image for the whole site. 