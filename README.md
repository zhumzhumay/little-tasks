<div align="center">

# Little Tasks

*Small Python console exercises: Tower of Hanoi, a laboratory CRM, a SQLite diary, and find-and-replace in a file.*

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) ![License: not specified](https://img.shields.io/badge/License-not%20specified-lightgrey?style=for-the-badge) ![Last commit](https://img.shields.io/github/last-commit/zhumzhumay/little-tasks?style=for-the-badge)

</div>

> Learning and homework exercises. Each folder is a separate console program, and the menus are in Russian.

## 📖 About

Little Tasks is a set of short Python programs written while learning the language. One script solves the Tower of Hanoi and prints every move. Another is an object-oriented console CRM for a medical laboratory that runs analyses: clients order tests and employees review those orders, with the data kept in memory for a single run. A third script is a daily planner stored in SQLite, and a fourth replaces every match of a pattern in a text file. A Russian Word write-up next to the CRM explains the six classes and how inheritance, encapsulation, and operator overloading are used.

## ✨ Features

- **Tower of Hanoi** (`Hanoi/`) — asks for a number of disks, moves the stack across three pegs, and prints each move (disk, source peg, destination peg, and the contents of the pegs) together with the final step count.
- **Laboratory CRM** (`crm240123/`) — register or sign in as a client or an employee. Clients order ОАК (1500 тг), ОАМ (1200 тг), or витамин Д (4000 тг), leave a phone number for a consultation, or view the latest result. Employees list clients, list ordered analyses, and close consultation requests. A guest calculator totals the chosen services. Prices use an overloaded `+` on the analysis classes. Accounts and orders last until the process exits.
- **Diary** (`dairy/`) — add a note with text, a date (`YYYY-MM-DD`), and a time (`HH:MM:SS`); show notes for today, tomorrow, or a chosen date; edit the text, date, or time; or delete a note. Notes are stored in a SQLite `notes` table.
- **Replace in a file** (`files os/`) — asks for a file path, a search expression, and a replacement, then writes the UTF-8 file back with every match changed. The search text is a regular expression. The file must exist and be writable.

## 🛠 Tech Stack

| Piece | Used for |
| --- | --- |
| Python 3.10+ | All four scripts. The CRM and the diary use `match` / `case`. |
| `sqlite3` | Diary storage in `dairy/mydairy.db` |
| `os`, `re` | Checking that a file exists and is writable, and replacing matches |
| Microsoft Word | OOP notes for the CRM (`описание ооп проекта. CRM.docx`) |

Everything imported by the scripts comes from the Python standard library. The repository has no `requirements.txt` and no third-party packages.

## 📁 Project Structure

```text
little-tasks/
├── Hanoi/
│   ├── hanoi.py                         # Print each Hanoi move and the step count
│   └── popfunc.py                       # Read the disk count and compare values
├── crm240123/
│   ├── main.py                          # Greeting, login, registration, price calculator
│   ├── classes.py                       # User, Client, Employee, Analizy, Vitamins, Generals
│   └── описание ооп проекта. CRM.docx   # Russian write-up of the class design
├── dairy/
│   ├── dairy.py                         # Diary menu: add, list, edit, and delete notes
│   └── mydairy.db                       # SQLite file (tables notes and lists)
├── files os/
│   └── main.py                          # Replace every match in a UTF-8 text file
├── .gitignore
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or newer. The CRM and the diary rely on structural pattern matching, which arrived in Python 3.10.
- No extra packages. A virtual environment is optional.

### Installation

```bash
git clone https://github.com/zhumzhumay/little-tasks.git
cd little-tasks
```

### Diary database path

`dairy/dairy.py` opens a fixed path on the author's machine:

```python
sqlite3.connect("C:/Users/aiman/Desktop/justcode/HW/project_sql/mydairy.db")
```

Point that string at `dairy/mydairy.db` in this repository (or at another SQLite file with the same `notes` table: `id`, `text`, `date`, `time`) before running the diary elsewhere. The committed database already contains that table. The script queries `notes` and leaves the `lists` table unused.

From the `dairy/` directory this path matches the file in the repo:

```python
sqlite3.connect("mydairy.db")
```

## 💡 Usage

Run each script with Python 3. Sibling imports resolve when you launch a file by its path from the repository root.

### Tower of Hanoi

```bash
python Hanoi/hanoi.py
```

Type the disk count at `Введите количество колец:`. A run with 2 disks prints:

```text
Введите количество колец: 2
2 1 2
{1: [1], 3: [], 2: [2]}
1 1 3
{1: [], 3: [1], 2: [2]}
2 2 3
{1: [], 3: [1, 2], 2: []}
ГОТОВО!!! Количество шагов: 3
```

Each move line is the disk, the peg it leaves, and the peg it moves to. The dictionary is the three pegs after that move.

### Laboratory CRM

```bash
python crm240123/main.py
```

The opening menu is:

1. Sign in to an existing account.
2. Register a client or an employee.
3. Total the price of analyses without an account.

The script creates three accounts at startup:

| Role | Login | Password |
| --- | --- | --- |
| Client | `samm` | `123` |
| Client | `sal` | `123` |
| Employee | `ann` | `123` |

A new login has to be one Python name (letters, digits, and underscores, not starting with a digit). The script keeps each account under that name.

After sign-in, a client can order an analysis (`1`), request a consultation (`2`), show the latest result (`3`), or switch account (`4`). An employee can list clients (`1`), list analyses (`2`), process consultation requests (`3`), or switch account (`4`). Enter `1` at the follow-up prompt to return to that menu.

For the price calculator, type service numbers with no spaces or commas. `1` is ОАК, `2` is ОАМ, and `3` is витамин Д, so `13` is ОАК plus витамин Д. The script prints the sum in tenge and returns to the opening menu.

### Diary

After the database path in `dairy/dairy.py` points at a readable `mydairy.db`:

```bash
python dairy/dairy.py
```

| Choice | Action |
| --- | --- |
| 1 | New note: text, date `YYYY-MM-DD`, time `HH:MM:SS` |
| 2 | Notes for today |
| 3 | Notes for tomorrow |
| 4 | Notes on a date you type (`YYYY-MM-DD`) |
| 5 | Edit or delete a note by its id |

Enter `0` when the script asks whether to return to the main menu.

### Replace text in a file

```bash
python "files os/main.py"
```

The prompts ask for:

1. A file name in the current directory, or a full path.
2. The expression to replace.
3. The text to write in its place.

The file is read and written as UTF-8. The expression is passed to `re.sub`. If it is not a valid regular expression, the script tries once more with a backslash in front of the first character. If the original text is absent, it prints `Данного выражения в файле нет`.

## 🤝 Contributing

Issues and pull requests are welcome.

1. Fork the repository.
2. Create a branch for your change.
3. Commit with a clear message.
4. Open a pull request.

## 📄 License

No license has been chosen for this repository yet. Until one is added, all rights are reserved by default. A `LICENSE` file may be added later.

## 👤 Author

**Aiman Zhumabayeva** — [github.com/zhumzhumay](https://github.com/zhumzhumay)
