# Library Management System (C++)

A console program for running a small library. Members register, log in, borrow and return books and see their history; an admin account manages the catalogue and sees every loan. Written in April 2025 to practise object-oriented C++ and the standard library.

## Features

- **Members:** list books, borrow an available book, return it, see what they have on loan and their full borrowing history.
- **Admin:** add books, list books and users, register users, see current loans, every borrow record and any member's history.
- Each loan is a `BorrowRecord` with its borrow date and, once the book is back, its return date (YYYY-MM-DD).
- Starts with 4 sample books, so it can be tried straight away.

## Design

Four classes: `Book`, `User`, `BorrowRecord` and `Library`. `Library` owns the data in STL containers (`std::vector`, `std::map`) and runs the menus.

## Build and run

```bash
g++ -std=c++17 -o library library_management.cpp
./library
```

## Limitations

A learning project: data lives in memory and is lost on exit, passwords are stored in plain text, and the admin login is hard-coded (`admin@library.com` / `admin123`).
