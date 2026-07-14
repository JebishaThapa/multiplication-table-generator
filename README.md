# Multiplication Table Generator

A terminal-based Python application that generates a dynamically formatted multiplication table using Unicode box-drawing characters.

## Overview

This project creates multiplication tables of any size specified by the user. Instead of hardcoding the layout, the program automatically calculates the required column width based on the largest value in the table and builds the borders dynamically.

## Features

- User-defined table size
- Dynamic cell width calculation
- Unicode box-drawing table
- Automatic alignment of numbers
- Clean terminal output
- No external libraries required

## Example

```
Enter the table size (e.g., 3, 5, 10): 5

┌────┬────┬────┬────┬────┐
│1   │2   │3   │4   │5   │
├────┼────┼────┼────┼────┤
│2   │4   │6   │8   │10  │
...
└────┴────┴────┴────┴────┘
```

## Project Structure

```
multiplication-table-generator/
│
├── multiplication_table.py
└── README.md
```

## Concepts Used

- User input
- Variables
- Arithmetic operations
- Nested loops
- String formatting
- Unicode characters
- Dynamic width calculation

## How to Run

```bash
python multiplication_table.py
```

## Author

Jebisha Thapa
