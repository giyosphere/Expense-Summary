# Expense Summary Calculator

A simple JavaScript program that analyzes a list of expenses and generates an expense summary. The program calculates:

- Total expenses
- Total expenses by category
- Largest expense
- Expense summary object

## Requirements

Before running the program, make sure you have:

- Visual Studio Code
- Node.js installed on your computer

To verify that Node.js is installed, open the VS Code terminal and run:

```bash
node -v
```

If a version number is displayed (for example, `v22.5.0`), Node.js is installed correctly.

---

## How to Run

### 1. Open the Project

Open the folder containing `script.js` in Visual Studio Code.

### 2. Open the Terminal

In VS Code, open the terminal by:

- Selecting **Terminal → New Terminal**

or

- Pressing **Ctrl + `** (backtick)

### 3. Run the Program

In the terminal, type:

```bash
node script.js
```

Then press **Enter**.

---

## Expected Output

```text
{
  total: 97,
  foodTotal: 42,
  transportTotal: 15,
  largestExpense: { id: 4, category: 'books', amount: 40 }
}
42
0
{ id: 4, category: 'books', amount: 40 }
```

### Output Explanation

- The first output displays the complete expense summary.
- The second output (`42`) is the total amount spent on **food**.
- The third output (`0`) shows there are no expenses in the **health** category.
- The fourth output displays the **largest expense**, which is the books purchase worth **40**.

---

## File Structure

```text
project-folder/
│
├── script.js
└── README.md
```

---

## Program Features

- Calculates the total amount of all expenses.
- Calculates the total amount spent in a specific category.
- Finds the expense with the highest amount.
- Generates a summary object containing useful expense statistics.
- Uses JavaScript array methods such as `reduce()` and `filter()`.

---

## Functions

| Function | Description |
|----------|-------------|
| `calculateTotal(expenses)` | Returns the total amount of all expenses. |
| `calculateCategoryTotal(expenses, category)` | Returns the total amount spent for a specific category. |
| `findLargestExpense(expenses)` | Returns the expense object with the highest amount. |
| `createExpenseSummary(expenses)` | Creates an object containing the total expenses, category totals, and the largest expense. |

---

## Sample Expense Data

```javascript
const expenses = [
  { id: 1, category: 'food', amount: 24 },
  { id: 2, category: 'transport', amount: 15 },
  { id: 3, category: 'food', amount: 18 },
  { id: 4, category: 'books', amount: 40 },
];
```

This sample data is used to demonstrate how the program calculates totals and identifies the largest expense.

## Project URL
https://roadmap.sh/projects/js-expense-summary