# Linux Basics Notes

## Purpose
This repository documents my journey learning Linux command-line basics and Git version control using a Unix-like terminal on Windows.

## Commands Learned
- pwd – print current directory
- ls – list files and folders
- cd – change directory
- touch – create a file
- mkdir – create a directory
- mv – move or rename files
- cp – copy files
- rm – remove files
- cat – display file contents
- less – view files page by page

## Practice Exercises

### Basic Exercises
- Create a folder called `practice`
- Create a file called `notes.txt`
- Write text into the file
- Move the file into the `practice` folder
- Display the file contents in the terminal

### Grep, Find, and Pipes Practice
In this section, I practiced searching text in files and directories using `grep` and `find`, as well as combining commands with pipes `|`. These exercises helped me understand **pattern searching, filtering, and command chaining** in Linux.

**Exercises Performed:**
- `grep "pattern" file.txt` – search for text inside a file
- `grep -r "pattern" folder/` – search recursively in folders
- `find . -name "*.txt"` – find files with `.txt` extension
- `find . -name "*.txt" -exec grep "hello" {} \;` – search inside found files
- `grep "errors" *.txt | wc -l` – count occurrences using pipes
- Other variations combining `grep`, `find`, `xargs`, and `wc`

**Practice Folder:** `practice/`

### Screenshots
Screenshots of terminal outputs for the exercises will be added here in the future in the `screenshots/` folder.
