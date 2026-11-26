Live URL:

https://aminbiography.github.io/bank-posh/

Login Email: cash@deposit.com

Password: secret


# Bank Posh – Online Banking Deposit & Withdrawal Simulator

A browser-based **Banking Balance Management Application** developed using HTML5, CSS3, and vanilla JavaScript. The project provides a simple banking interface with login functionality, deposit operations, withdrawal operations, and real-time balance calculations.

The application demonstrates how JavaScript can manage financial values, process user input, update transaction summaries, and dynamically display account balances through DOM manipulation.

## Live Demo

[Open Bank Posh](https://aminbiography.github.io/bank-posh/)

## Demo Login Credentials

Use the following credentials to access the balance management interface:

| Field | Demo Credentials |
|---|---|
| Email | `cash@deposit.com` |
| Password | `secret` |

**Note:** These are hardcoded demonstration credentials, not secure authentication credentials.

## Project Overview

Bank Posh is a front-end banking simulation that demonstrates basic deposit and withdrawal operations.

The application begins with a login interface. After successful credential verification, the user is redirected to the balance form, where three summary cards display the deposit total, withdrawal total, and available balance.

Users can enter an amount to deposit or withdraw. JavaScript processes the entered values, updates the corresponding transaction totals, and recalculates the displayed balance.

The project uses the Document Object Model (DOM) to dynamically update financial information without requiring a page refresh.

## Project Objective

The objective of this project is to develop a browser-based banking balance management application for coding exploration, research, and practical experimentation with web development. It provides an opportunity to explore HTML form inputs, JavaScript logical functions, conditional statements, event handling, numerical calculations, and DOM manipulation while understanding the core principles and techniques involved in creating interactive financial applications.

## Features

- **Login Interface:** Provides an email and password input interface.
- **Credential Verification:** Checks the entered email and password against predefined demonstration credentials.
- **Deposit Operation:** Adds an entered amount to the deposit total and available balance.
- **Withdrawal Operation:** Adds an entered amount to the withdrawal total and subtracts it from the available balance.
- **Deposit Summary:** Displays the accumulated deposit amount.
- **Withdrawal Summary:** Displays the accumulated withdrawal amount.
- **Balance Summary:** Displays the current calculated balance.
- **Dynamic DOM Updates:** Updates financial values directly on the page.
- **Input Field Reset:** Clears the deposit or withdrawal input after processing.
- **Responsive Grid Layout:** Uses CSS Grid with adaptable columns for transaction cards and input sections.
- **Interactive Buttons:** Handles login, deposit, and withdrawal actions through JavaScript event listeners.

## Banking Operations

### 1. Login

The login interface accepts an email address and password.

When the user clicks the Login button:

- JavaScript retrieves the entered email address.
- JavaScript retrieves the entered password.
- The credentials are compared with the predefined values.
- Successful verification redirects the user to `form.html`.
- Incorrect credentials display an alert message.

### 2. Cash Deposit

The deposit operation increases the total deposited amount and the available balance.

**Calculation:**

\[
\text{New Deposit Total} =
\text{Previous Deposit Total} + \text{Deposit Amount}
\]

\[
\text{New Balance} =
\text{Previous Balance} + \text{Deposit Amount}
\]

### 3. Cash Withdrawal

The withdrawal operation increases the total withdrawn amount and decreases the available balance.

**Calculation:**

\[
\text{New Withdrawal Total} =
\text{Previous Withdrawal Total} + \text{Withdrawal Amount}
\]

\[
\text{New Balance} =
\text{Previous Balance} - \text{Withdrawal Amount}
\]

### 4. Balance Management

The balance section displays the current amount after deposit and withdrawal operations.

The initial balance displayed by the application is **20,000,000**.

The balance is updated dynamically whenever a deposit or withdrawal operation is performed.

## Logical Functions

The JavaScript implementation uses logical operations, conditional statements, event listeners, numerical conversions, and DOM manipulation to control the banking application.

### 1. Login Authentication Logic

**Purpose:** Verifies the demonstration login credentials and controls access to the balance form.

**Logical process:**
- Registers a click event listener on the Login button.
- Retrieves the email input value.
- Retrieves the password input value.
- Compares both values with the predefined credentials.
- Redirects the user when both credentials match.
- Displays an alert when the credentials do not match.

```javascript
document.getElementById('btn-submit').addEventListener('click', function () {
    const emailField = document.getElementById('user-email');
    const email = emailField.value;

    const passwordField = document.getElementById('user-password');
    const password = passwordField.value;

    if (email === "cash@deposit.com" && password === "secret") {
        window.location.href = 'form.html';
    } else {
        alert('wrong');
    }
});
```

### 2. Deposit Function

**Purpose:** Processes a deposit and updates the deposit summary and available balance.

**Logical process:**
- Registers a click event listener on the Deposit button.
- Retrieves the entered deposit amount.
- Converts the input string into a numerical value using `parseFloat()`.
- Clears the deposit input field.
- Retrieves the previous deposit total.
- Adds the new deposit amount to the previous total.
- Retrieves the previous balance.
- Adds the deposit amount to the available balance.
- Updates both displayed values.

```javascript
document.getElementById('btn-deposit').addEventListener('click', function () {
    const depositField = document.getElementById('deposit-field');

    const newDepositAmountString = depositField.value;
    const newDepositAmount = parseFloat(newDepositAmountString);

    depositField.value = '';

    const depositTotalElement = document.getElementById('deposit-total');

    const previousDepositTotalString = depositTotalElement.innerText;
    const previousDepositTotal = parseFloat(previousDepositTotalString);

    const newDepositTotal = previousDepositTotal + newDepositAmount;
    depositTotalElement.innerText = newDepositTotal;

    const balanceTotalElement = document.getElementById('balance-total');

    const previousBalanceTotalString = balanceTotalElement.innerText;
    const previousBalanceTotalAmount = parseFloat(previousBalanceTotalString);

    const newBalanceTotal = previousBalanceTotalAmount + newDepositAmount;
    balanceTotalElement.innerText = newBalanceTotal;
});
```

### 3. Withdrawal Function

**Purpose:** Processes a withdrawal and updates the withdrawal summary and available balance.

**Logical process:**
- Registers a click event listener on the Withdraw button.
- Retrieves the entered withdrawal amount.
- Converts the input string into a numerical value using `parseFloat()`.
- Clears the withdrawal input field.
- Retrieves the previous withdrawal total.
- Adds the new withdrawal amount to the previous total.
- Retrieves the previous balance.
- Subtracts the withdrawal amount from the available balance.
- Updates both displayed values.

```javascript
document.getElementById('btn-withdraw').addEventListener('click', function () {
    const withdrawField = document.getElementById('withdraw-field');

    const newWithdrawAmountString = withdrawField.value;
    const newWithdrawAmount = parseFloat(newWithdrawAmountString);

    withdrawField.value = '';

    const withdrawTotalElement = document.getElementById('withdraw-total');

    const previousWithdrawTotalString = withdrawTotalElement.innerText;
    const previousWithdrawTotal = parseFloat(previousWithdrawTotalString);

    const newWithdrawTotal = previousWithdrawTotal + newWithdrawAmount;
    withdrawTotalElement.innerText = newWithdrawTotal;

    const balanceElement = document.getElementById('balance-total');

    const previousBalanceTotalString = balanceElement.innerText;
    const previousBalanceTotal = parseFloat(previousBalanceTotalString);

    const newBalanceTotal = previousBalanceTotal - newWithdrawAmount;
    balanceElement.innerText = newBalanceTotal;
});
```

## JavaScript Concepts and Logical Operations

The project demonstrates several important JavaScript programming concepts.

| Concept | Application |
|---|---|
| `addEventListener()` | Handles login, deposit, and withdrawal button clicks |
| `getElementById()` | Selects HTML elements by their IDs |
| `.value` | Retrieves user input from form fields |
| `.innerText` | Reads and updates displayed financial values |
| `parseFloat()` | Converts numerical strings into floating-point numbers |
| `if...else` | Verifies login credentials |
| `===` | Performs strict equality comparisons |
| `&&` | Checks whether both login conditions are satisfied |
| `+` | Calculates deposit and withdrawal totals |
| `-` | Calculates the updated balance after withdrawal |
| `window.location.href` | Redirects the user to the balance form |
| `alert()` | Displays an incorrect-login message |

## Banking Calculation Logic

The application maintains three primary financial values.

| Variable / Element | Responsibility |
|---|---|
| `deposit-total` | Displays the accumulated deposit amount |
| `withdraw-total` | Displays the accumulated withdrawal amount |
| `balance-total` | Displays the current available balance |

The balance calculation follows this formula:

\[
\text{Current Balance} =
\text{Initial Balance} +
\text{Total Deposits} -
\text{Total Withdrawals}
\]

This calculation represents the application's displayed balance logic. It does not represent a verified bank account balance.

## Technologies Used

- **HTML5:** Structures the login interface, balance dashboard, input fields, and transaction sections.
- **CSS3:** Provides visual styling, colors, spacing, and layout.
- **JavaScript:** Implements login checks, deposit and withdrawal operations, and balance calculations.
- **DOM Manipulation:** Updates transaction totals and balance values dynamically.
- **JavaScript Event Listeners:** Handle user interactions through button clicks.
- **CSS Grid:** Organizes the banking summary cards and transaction sections.
- **CSS Flexbox:** Aligns the login page and its content.

## Project Structure

```text
bank-posh/
│
├── js/
│   ├── login.js       # Login credential verification
│   ├── deposit.js     # Deposit calculation and balance update
│   └── withdraw.js    # Withdrawal calculation and balance update
│
├── index.html         # Login interface
├── form.html          # Deposit, withdrawal, and balance interface
└── README.md          # Project documentation
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/aminbiography/bank-posh.git
```

### 2. Navigate to the Project Directory

```bash
cd bank-posh
```

### 3. Run the Application

Open `index.html` in your preferred web browser.

You can also use a local development server to run the application.

### 4. Access the Banking Interface

Use the demonstration login credentials:

```text
Email: cash@deposit.com
Password: secret
```

After successful login, the application redirects to the balance form.

## User Workflow

The application follows this basic execution sequence:

1. Open the login page.
2. Enter the demonstration email address and password.
3. Click the Login button.
4. Access the balance management interface.
5. Enter an amount in the Cash Deposit field and click Deposit.
6. Enter an amount in the Cash Withdraw field and click Withdraw.
7. View the updated deposit total, withdrawal total, and available balance.

## Project Limitations

- Login credentials are hardcoded in client-side JavaScript.
- There is no backend authentication or user account management.
- Financial values are maintained in browser memory and are not stored in a database.
- Transaction data is not persistent across page reloads.
- Deposit and withdrawal inputs do not have sufficient validation.
- The withdrawal operation does not check whether the available balance is sufficient.
- Negative values and invalid numerical inputs are not properly handled.
- There is no transaction history or transaction record system.
- The application is a front-end simulation and is not connected to any real banking service.
- The displayed initial balance is a predefined demonstration value.

## Potential Enhancements

- Implement secure authentication using a backend service.
- Add user registration and account management.
- Introduce input validation for deposit and withdrawal amounts.
- Prevent withdrawals that exceed the available balance.
- Add transaction history with dates and transaction types.
- Store account and transaction information in a database.
- Implement persistent balance management.
- Add multiple account support.
- Improve error messages and transaction confirmations.
- Introduce responsive dashboard enhancements.
- Add account statements and transaction summaries.

These are potential improvements and are not currently implemented features.

## Security Notice

Bank Posh is a front-end banking simulation intended for coding exploration, research, and interface experimentation. It does not provide secure authentication, financial transaction processing, or persistent account management.

**Do not use real banking credentials, personal financial information, or actual money with this application.**

## Author

**Mohammad Aminul Islam**

GitHub: [aminbiography](https://github.com/aminbiography/)

## License

This project is licensed under the MIT License.

Copyright (c) 2026 Mohammad Aminul Islam

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

#BankPosh #BankingApplication #BankingSimulator #OnlineBanking #BalanceManagement #CashDeposit #CashWithdrawal #DepositFunction #WithdrawalFunction #BankBalance #FinancialApplication #JavaScriptLogic #JavaScriptFunctions #LogicalFunctions #ConditionalStatements #DOMManipulation #EventHandling #HTML5 #CSS3 #JavaScript #FrontendDevelopment #WebDevelopment #CodingExploration #ResearchProject #MohammadAminulIslam

---

  
