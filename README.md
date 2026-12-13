# SpendSmart – Personal Expense Tracker

A simple web-based expense tracker written in **Python 3** using only the standard library. It runs a small local server and opens in your browser, so you can manage your spending with buttons and forms.

## Features

- Add, view, edit and delete expenses
- Filter expenses by category
- Monthly budget with warnings at 80% and 100%
- "Safe to spend per day" tip
- No-spend day streak
- Category chart with percentage bars
- Input validation (letters, empty fields, negative numbers, wrong dates)
- Automatic saving to a JSON file

## Requirements

- Python 3.10 or newer
- No external libraries (standard library only: `json`, `calendar`, `html`, `webbrowser`, `datetime`, `http.server`, `urllib`)

## How to Run

1. Download or clone this repository.
2. Open the folder in VS Code (or any terminal).
3. Run:

```bash
python web_app.py
```

(On Mac use `python3 web_app.py`; on Windows `py web_app.py` also works.)

4. The browser opens automatically at `http://127.0.0.1:8000`.
5. Keep the terminal open while using the site. Press `Ctrl+C` to stop.

## How to Use

| Action | How |
|---|---|
| Add expense | Fill in the form (amount, category, note, date) and click **Add expense** |
| Edit expense | Click **Edit** in the table row |
| Delete expense | Click **Delete**, then confirm |
| Filter | Click a category link above the table |
| Set budget | Enter an amount in the **Budget** box and click **Save budget** |

## Data Structure

- One expense = a **dictionary**: `{"id", "date", "amount", "category", "note"}`
- All expenses = a **list** of dictionaries
- Data is saved automatically to `expenses.json` after every change

## Project Structure

```
personal-expense-tracker/
├── web_app.py       # the whole program
├── expenses.json    # created automatically on first save
└── README.md
```

## Screenshots

*(Add your screenshots here)*

![Home page](screenshots/home.png)
![Edit page](screenshots/edit.png)
![Input validation](screenshots/validation.png)

## Testing

Manual test cases are described in the project report (input → expected output → actual output).

## Use of AI Tools

This project was created with the help of an AI assistant (Claude by Anthropic) for code generation and explanations. I reviewed the code and can explain every part of it.

## Author

[Your name], [Group] – [University/Course], 2026
