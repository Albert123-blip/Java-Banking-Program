# 🏦 Java Banking Program

A simple Java console banking application that simulates basic banking operations. This project was built to practice Java fundamentals such as methods, loops, user input, conditional statements, and basic financial calculations.

## Features

* View current account balance
* Deposit money into the account
* Withdraw money from the account
* Prevents negative deposits
* Prevents negative withdrawals
* Prevents withdrawals that exceed the available balance
* Menu-driven console interface
* Exit option to close the application

## Technologies Used

* Java
* IntelliJ IDEA

## How It Works

1. The program displays a banking menu with four options.
2. The user selects an option:

   * Show Balance
   * Deposit
   * Withdraw
   * Exit
3. Deposits increase the account balance.
4. Withdrawals decrease the account balance if sufficient funds are available.
5. The program validates user input and displays appropriate error messages when necessary.
6. The menu continues to display until the user chooses to exit.

## Example

```text
*****************
BANKING PROGRAM
*****************
1. Show Balance
2. Deposit
3. Withdraw
4. Exit
*****************

Enter your choice (1-4): 2
Enter an amount to be deposited: 500

Enter your choice (1-4): 1
$500.00

Enter your choice (1-4): 3
Enter amount to be withdrawn: 200

Enter your choice (1-4): 1
$300.00
```

## Concepts Practiced

* Variables and data types
* User input with `Scanner`
* Methods and method calls
* `while` loops
* `switch` expressions
* Conditional statements (`if` / `else`)
* Input validation
* Basic financial calculations
* Formatted output using `System.out.printf()`

## Author

**Albert123-blip**
