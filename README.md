# CashTrack

CashTrack is a lightweight, command-line interface (CLI) expense tracker written in C. It eliminates manual paper log records, helping students and everyday users manage budgets through local data persistence.

---

## Features
* **Menu-Driven Interface:** Simple numeric menu to add, view, search, and edit records instantly.
* **Persistent Binary Storage:** Saves your expenses locally to a binary data file for fast, secure file access.
* **Unique Tracking IDs:** Automated identifier generation (e.g., `EXP01`) assigned to every single transaction.
* **Smart Verification:** Double-checks inputs with a confirmation prompt before writing any data.
* **Visual Alerts:** Utilizes dynamic ASCII colour-coding to clearly differentiate success messages from error warnings.

---

## Getting Started

### Prerequisites
To build and run CashTrack, you need a C compiler installed on your local computer:
* **GCC / Clang** (Linux/macOS)
* **MinGW / MSVC** (Windows)


## How to Use

When launched, the program greets you with a main dashboard menu:
```text
======================================
         CASHTRACK MAIN MENU          
======================================
1. Add a Record
2. View All Records
3. Edit Existing Record
4. Search Expense (by ID)
5. Exit
Enter choice [1-5]: 
```

### Adding an Expense Example:
1. Select Option `1`.
2. Answer the prompts:
   * **Amount:** `12.50`
   * **Merchant:** `University Cafeteria`
   * **Date:** `2026-06-29`
   * **Method:** `Cash`
   * **Notes:** `Lunch with classmates`
3. Confirm saving when prompted to commit the entry directly to `data.dat`.

---

## Project Directory
```text
expense-tracker/
├── README.md         # This overview guide
├── docs/
│   ├── design.md     # In-depth technical architecture and layout
│   └── changelog.md  # Version release history tracking
├── src/              # All application logic source (.c) files
├── include/          # Architectural header blueprints (.h)
└── data/             # Local binary application storage database
```

---

## Future Enhancements
* [ ] **Data Exporting:** Generate CSV reports for external software spreadsheets.
* [ ] **Monthly Insights:** Breakdown summaries categorizing highest spending habits.
* [ ] **Security Layer:** Introduce password encryption protections during user launch bootup.
