# Library Management System

A desktop library management app I built for a university project. It has a Python GUI and a SQL Server database.

## What it does

- Login page, then a main page for the library tables
- View, search, add and delete records
- Tables for admins, authors, books, late fees, loans, members, publishers and transactions
- `SQLQueryEdited.sql` has the database queries, and `ER Diagram.jpg` shows the database design

## Built with

Python with Tkinter, pyodbc, and Microsoft SQL Server.

## Run it

You need a local SQL Server with a database named `lms`, created from the queries in `SQLQueryEdited.sql`.

```sh
pip install pyodbc
python main.py
```

Note: the connection string in `main.py` uses my old computer name as the server. Change the `Server` value to your own SQL Server name before running.
