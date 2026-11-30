# 📚 Smart University Library Management System (C)

A feature-rich, console-based **Library Management System** written in C. Designed with persistent binary file storage, role-based access control, automated overdue fine calculations, reservation waitlists, and an analytical audit reporting engine.

---

## ✨ Key Features

### 🌐 Public Kiosk (No Login Required)
* **Pre-Seeded 50-Book Starter Catalog:** Automatically initializes with 50 curated academic, technical, and general titles across categories (`CS/IT`, `AI/ML`, `Software Eng`, `Mathematics`, `Electronics`, `Mechanical`, `Science`, `Fiction`, etc.).
* **Smart Case-Insensitive Search:** Filter the catalog dynamically by **Title**, **Author**, **Category**, or **ISBN**.
* **Trending & Top-Rated Leaderboard:** Ranks the top 5 most borrowed books alongside community star ratings.

### 🎓 Student & Faculty Member Portal
* **Self-Service Registration:** Generates unique Member IDs (`5001+`) secured with a 4-digit PIN.
* **Role-Based Borrowing Privileges:**
  * **Students:** Borrow up to **3 books** for **14 days** each.
  * **Faculty:** Borrow up to **6 books** for **30 days** each.
* **Waitlist / Reservation Queue:** If all copies of a book are checked out, members can join a FIFO waitlist (up to 10 members per book). Returned copies are automatically reserved for the first member in line.
* **Loan Renewals:** Extend active, non-overdue loans by **+7 days** (maximum 1 renewal per loan, provided no waitlist exists).
* **Return & Star Rating System:** Returning a book updates inventory in real-time and prompts the user to rate the book (`1–5 stars`).
* **Automated Fine Management:** Calculates overdue penalties at **Rs. 5.00/day** using system timestamps (`time.h`) and provides an integrated fine payment counter.

### 🛡️ Librarian Admin Console
* **Passcode Protected:** Secured with a default librarian passcode (`8888`).
* **Catalog & Inventory Control:** Add new book titles with custom shelf codes (`RACK-XX`) or restock additional copies of existing titles.
* **Member Governance:** View all registered members, monitor active loans/pending fines, and **Block/Unblock** member library cards.
* **Audit Report Export:** Generates a timestamped inventory and circulation summary file (`Library_Audit_Report.txt`).

---

## 🗂️ Project Structure & Data Persistence

The application persists all state across sessions using binary `.dat` files generated in the working directory:

| File / Artifact | Description |
| :--- | :--- |
| `smart_library_system_clean.c` | Complete source code for the application. |
| `library_books.dat` | Binary storage for book metadata, stock counts, ratings, and waitlists. |
| `library_members.dat` | Binary storage for member profiles, PINs, loan counts, and fine balances. |
| `library_loans.dat` | Binary ledger of all active and historical borrowing transactions. |
| `Library_Audit_Report.txt` | Plain-text inventory report generated from the Admin Console. |

---

## 🚀 Getting Started

### Prerequisites
* A standard C compiler (`GCC`, `Clang`, or `MSVC`).

### Compilation
Compile the source file using `gcc`:

```bash
gcc smart_library_system_clean.c -o smart_library
```

### Running the Application
Execute the compiled binary:

* **Linux / macOS:**
  ```bash
  ./smart_library
  ```
* **Windows:**
  ```cmd
  smart_library.exe
  ```

---

## ⚙️ System Configuration Constants

You can customize core library policies directly via preprocessor macros at the top of `smart_library_system_clean.c`:

```c
#define MAX_WAITLIST 10           // Max reservation queue size per book
#define LOAN_DAYS_STUDENT 14      // Loan duration for students (days)
#define LOAN_DAYS_FACULTY 30      // Loan duration for faculty (days)
#define MAX_BOOKS_STUDENT 3       // Concurrent borrow limit for students
#define MAX_BOOKS_FACULTY 6       // Concurrent borrow limit for faculty
#define FINE_PER_DAY 5.00         // Overdue fine rate per day (Rs.)
#define LIBRARIAN_PASSCODE 8888   // Default Admin Console passcode
```

---

## 🖥️ Usage Quick-Guide

1. **First Launch:** On initial startup, `seedStarterCatalogIfEmpty()` populates `library_books.dat` with 50 books (IDs `1001`–`1050`).
2. **Register a Member:** Select Option `4` from the main menu to create a Student or Faculty account and note your assigned **Member ID** (e.g., `5001`).
3. **Borrow & Return:** Select Option `5`, log in with your Member ID and PIN, and borrow books using their Book ID (e.g., `1001`).
4. **Admin Access:** Select Option `6` and enter passcode `8888` to manage inventory, block/unblock users, or export audit reports.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
