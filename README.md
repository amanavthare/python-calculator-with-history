# Python Calculator with History

A simple command-line calculator developed using Python. It performs basic arithmetic operations and stores calculation history in a text file, allowing users to access previous calculations even after restarting the program.

## Features

- Addition, subtraction, multiplication and division
- Persistent calculation history
- View previous calculations
- Display recent calculations first
- Clear calculation history
- Division-by-zero handling
- Invalid input handling
- Missing file exception handling
- Interactive command-line interface
- No external dependencies

## Technologies Used

- Python 3
- Text file storage

## Python Concepts Used

- Variables and data types
- Functions
- Lists
- While loops
- For loops
- Conditional statements
- File handling
- Exception handling
- String methods
- Type conversion
- Break and return statements

## Project Structure

```text
python-calculator-with-history/
├── calculator.py
├── README.md
├── .gitignore
└── history.txt (automatically generated)
```

## How to Run

1. Install Python 3.
2. Download the calculator.py file.
3. Open the terminal in the project folder.
4. Run the following command:

```bash
python calculator.py
```

## Available Commands

| Command | Description |
|---|---|
| 10 + 5 | Addition |
| 10 - 5 | Subtraction |
| 10 * 5 | Multiplication |
| 10 / 5 | Division |
| history | View calculation history |
| clear | Clear calculation history |
| exit | Close the calculator |

Note: Enter spaces between numbers and operators. For example, use `10 + 5` instead of `10+5`.

## Sample Output

```text
-----SIMPLE CALCULATOR-----

Enter Calculation: 10 + 5
Result: 15

Enter Calculation: 20 * 5
Result: 100

Enter Calculation: history
20 * 5=100
10 + 5=15

Enter Calculation: clear
History Cleared

Enter Calculation: exit
Goodbye
```

## Learning Outcomes

This project helped me understand how to organize Python programs using functions, store and retrieve data using file handling, handle runtime exceptions and build interactive command-line applications.

## Future Improvements

- Support calculations without spaces
- Scientific calculator operations
- Calculation timestamps
- Graphical user interface
- Database-based history storage

## Author

Aman Avthare
