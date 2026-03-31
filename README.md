
# 🔐 Password Manager (CLI)
### Mini Project 7 (Python + pyperclip)

---

## 📌 Project Overview

A **simple command‑line password manager** written in Python.  
It lets you **save** passwords to a local text file and **retrieve** them later by **copying the password to your clipboard**—without printing it to the terminal.

> ⚠️ **Security Notice**
>
> This project stores passwords in **plain text** for learning purposes.  
> Do **not** use it for real credentials. See **Security & Next Steps** for safer approaches.

---

## ✨ Features

- Save website–password pairs to a local file (`passwords.txt`)
- Retrieve a password by website and **copy it to clipboard** (hidden from screen)
- Simple, beginner‑friendly CLI loop (Save / Get / Exit)
- No external database or complex setup

---

## 🧰 Tech Stack

- **Python 3.8+**
- Library: **`pyperclip`** (cross‑platform clipboard)
- Standard library: `os` (currently not used), `io`

---

## ✅ Requirements & Installation

1. **Install Python** (3.8 or newer recommended).

2. **Install dependencies:**
   ```bash
   pip install pyperclip
``

3.  **Linux clipboard helpers (only if needed):**  
    `pyperclip` may require `xclip` or `xsel`:
    ```bash
    # Debian/Ubuntu
    sudo apt-get update && sudo apt-get install -y xclip
    # or
    sudo apt-get install -y xsel
    # Fedora
    sudo dnf install -y xclip
    ```

> Windows and macOS usually work out of the box.

***

## ▶️ How to Run

1.  Save your script as `password_manager.py`.
2.  Run:
    ```bash
    python password_manager.py
    ```
3.  Choose an option in the menu:
    *   **1**: Save Password
    *   **2**: Get Password (copies to clipboard; not shown)
    *   **3**: Exit

***

## 🧪 Example Session

    1. Save Password
    2. Get Password
    3. Exit
    Choose an option: 1
    Enter website: example.com
    Enter password: My$tr0ngP@ss

    1. Save Password
    2. Get Password
    3. Exit
    Choose an option: 2
    Enter website: example.com
    Password copied to clipboard!

    1. Save Password
    2. Get Password
    3. Exit
    Choose an option: 3
    Exiting...

***

## 📁 Data Storage Format

Passwords are stored in a text file named **`passwords.txt`** in the same directory.  
Each line contains one record:

    <website><||><password>

> **Note on delimiter in your code:**  
> If your source contains `&lt;||&gt;` (HTML-escaped), you can replace it with the literal string `<||>` in both `write` and `split` for readability. Functionally it works as‑is because both sides use the same delimiter.

***

## 🧠 How It Works (Logic)

*   **Save Password**
    *   Prompt for `website` and `password`
    *   Append `website<||>password` to `passwords.txt`

*   **Get Password**
    *   Prompt for `website`
    *   Scan the file line by line
    *   If a line contains the website, split by the delimiter and **copy** the password to the clipboard:
        ```python
        pyperclip.copy(password)
        ```
    *   If not found, print a helpful message

***

## 🧯 Troubleshooting

*   **Clipboard not working (Linux):** install `xclip` or `xsel` (see Requirements).
*   **File not found:** the script creates `passwords.txt` on first save; ensure you have write permissions to the folder.
*   **Multiple matches:** current logic matches the first line that **contains** the website substring. Prefer exact matching or a stricter format (see Next Steps).

***

## 🔒 Security & Next Steps (Recommended)

This project is **for learning only**. For anything beyond demos:

1.  **Encrypt at rest:** use `cryptography` (Fernet) to encrypt the file contents.
2.  **Master password:** derive a key from a master password (PBKDF2) and decrypt on demand.
3.  **Exact lookups:** store as CSV/JSON; match exact `website` keys (case‑insensitive).
4.  **Hashing is not enough:** passwords must be **encrypted** (hashing is one‑way).
5.  **Use OS keychain:** consider `keyring` to store secrets in Windows Credential Manager, macOS Keychain, or GNOME Keyring.
6.  **Mask input:** use `getpass.getpass()` so the password isn’t echoed when saving.

***

## 📁 Suggested Project Structure

    password-manager-cli/
    ├─ password_manager.py
    └─ README.md

***

## 👤 Author

**Aakash Harit**  
Python Mini Projects | Security Utilities (Learning)

***

## 📄 License

This project is intended for **educational and learning purposes only**.  
Do not use it to store sensitive real‑world credentials.


