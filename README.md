# WebTV

A video sharing desktop app built around a relational database. Members can sign up, browse and search videos, watch them and save favourite categories. Administrators can manage members and files.

Team project for IFT2935 (Databases) at Université de Montréal, winter 2024.

![WebTV](src/images/WebTV.png)

## Database

The SQL Server schema covers administrators, members, themes, video files and keywords, along with search and viewing history.

- `db/LDD_LMD.sql`: schema and seed data
- `db/T- SQL.sql`: triggers
- `db/requete.sql`: queries

## Stack

Python, Tkinter, Pillow, Microsoft SQL Server, pyodbc.

## Running locally

1. Start a SQL Server instance and run the scripts in `db/`.
2. Update the connection settings in `src/connectBDD.py`.
3. Install the dependencies and start the app:

```bash
pip install -r requirements.txt
python src/main.py
```

## Team

Hugo de Sousa ([@hugdesousa](https://github.com/hugdesousa)) and [@peterhadddad](https://github.com/peterhadddad).
