# Week Two Assignment — Python Lists

This repository contains a simple Python script that performs basic list operations for the Week Two assignment.

## What the script does
1. Creates an empty list called `my_list`  
2. Appends `10, 20, 30, 40`  
3. Inserts `15` at the second position  
4. Extends with `[50, 60, 70]`  
5. Removes the last element  
6. Sorts the list in ascending order  
7. Prints the index of `30`

## How to run

### Check Python is installed
- **Windows (PowerShell or Command Prompt):**
  ```
  py --version
  ```
  If that doesn't work, try:
  ```
  python --version
  ```

- **macOS / Linux (Terminal):**
  ```
  python3 --version
  ```

### Run the script
1. Download `week2.py` to a folder on your computer.
2. Open a terminal/command prompt in that folder.
3. Run one of the following:

- **Windows:**
  ```
  py week2.py
  ```
  or
  ```
  python week2.py
  ```

- **macOS / Linux:**
  ```
  python3 week2.py
  ```

### Expected output
```
Final list: [10, 15, 20, 30, 40, 50, 60]
Index of 30: 3
```

## Upload to GitHub (web method)
1. Go to https://github.com and sign in.
2. Click **New** to create a repository (e.g., `week2-assignment`).
3. Leave it **Public**, then click **Create repository**.
4. Click **Add file → Upload files**.
5. Drag & drop `week2.py` (and this `README.md` if you want).
6. Click **Commit changes**.
7. Copy the link in your browser's address bar (e.g., `https://github.com/YOUR-USERNAME/week2-assignment`) and submit it.

## Optional: Upload with Git commands
From the folder that contains `week2.py`:
```bash
git init
git add week2.py README.md
git commit -m "Week Two Assignment: list operations"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/week2-assignment.git
git push -u origin main
```
