# Linux & Shell Lab 1: First Steps in the Terminal — Answer Sheet

**Name:** Medjouel Akram | **Group:** 03 | **Date:** —

---

## Part 0: Meet the terminal

| Reference | Question | Your answer |
| :--- | :--- | :--- |
| **Part 0, Q 1** | What did `whoami` print? | `Username` |
| **Part 0, Q 2** | What did `date` print? | `Today's date` |
| **Part 0, Q 3** | What did `echo Hello Linux` print? | `Hello Linux` |

---

## Part 1: Where am I? Moving around

| Reference | Question | Your answer |
| :--- | :--- | :--- |
| **Part 1, Q 1** | What does `cd` with no argument do? | Display the folder I am currently in (returns to the home directory) |
| **Part 1, Q 2** | What is the difference between `cd /tmp` and `cd tmp`? | `cd tmp` → enter the folder `tmp` inside the current directory<br>`cd /tmp` → enter the folder `tmp` in root (`/`) |
| **Part 1, Q 3** | Which folder are you in after `cd ../..` from `/home/student`? | The root (`/`) |

---

## Part 3: Write and read text files

| Reference | Question | Your answer |
| :--- | :--- | :--- |
| **Part 3, Q 1** | What will `cat notes.txt` show after `echo "Oops" > notes.txt`? | It will show `"Oops"` in `notes.txt` |

---

## Part 4: Get help and work faster

| Reference | Question | Your answer |
| :--- | :--- | :--- |
| **Part 4, Q 1** | What happens when you type `cd ~/lab1/do` and press `Tab`? | Linux automatically completes the folder name if it begins with `"do"` |
| **Part 4, Q 2** | Which option of `cp` asks before overwriting a file (use `man cp`)? | The option is: `-i` |

---

## Part 5: Mini challenge

| Reference | Question | Your answer |
| :--- | :--- | :--- |
| **Part 5, Task 1** | Go to your home directory and create the structure above | `cd ~`<br>`mkdir -p school/physics`<br>`touch school/exercises.txt`<br>`touch school/physics/formulas.txt`<br>`touch school/readme.txt` |
| **Part 5, Task 2** | Copy `readme.txt` to `readme_backup.txt`, then rename the backup to `old_readme.txt` | `cp school/readme.txt school/readme_backup.txt`<br>`mv school/readme_backup.txt school/old_readme.txt` |
| **Part 5, Task 3** | Display the content of all three text files with `cat` | `cat exercises.txt physics/formulas.txt readme.txt` |
| **Part 5, Task 4** | Show the full tree with `ls -R school` | `school/`<br>`  exercises.txt  physics/  readme.txt  old_readme.txt`<br>`school/physics:`<br>`  formulas.txt` |
| **Part 5, Task 5** | Delete `old_readme.txt`, then run `ls school` to prove it is gone | `rm old_readme.txt`<br>`ls school` |

---

## Homework: My Linux Library

| Reference | Question | Your answer |
| :--- | :--- | :--- |
| **Homework, Q 1** | In your home directory, create a folder `library` with three subfolders: `books`, `movies`, `music` | `cd ~`<br>`mkdir -p library/books library/music library/movies` |
| **Homework, Q 2** | In each subfolder, create a text file (`books.txt`, `movies.txt`, `music.txt`) and write at least 3 favorite titles, one per line, using `echo` with `>` and `>>` | `touch library/books/books.txt`<br>`touch library/music/music.txt`<br>`touch library/movies/movies.txt`<br>`echo "smart" > library/books/books.txt`<br>`echo "phone" >> library/books/books.txt`<br>`echo "bigen" > library/music/music.txt`<br>`echo "stop" >> library/music/music.txt`<br>`echo "deep" > library/movies/movies.txt`<br>`echo "loop" >> library/movies/movies.txt` |
| **Homework, Q 3** | Create a file `library/about.txt` containing your full name, your group, and today's date | `cd library`<br>`touch about.txt`<br>`echo "Akram Med" > about.txt`<br>`echo "Group 3" >> about.txt`<br>`date >> about.txt` |
| **Homework, Q 4** | Copy `books/books.txt` to `books/books_backup.txt` | `cp books/books.txt books/books_backup.txt` |
| **Homework, Q 5** | Rename `movies/movies.txt` to `movies/films.txt` | `mv movies/movies.txt movies/films.txt` |
| **Homework, Q 6** | Create a folder `library/archive` and move `books_backup.txt` into it | `mkdir library/archive`<br>`mv library/books/books_backup.txt library/archive` |
| **Homework, Q 7** | Use `head -n 2` and `tail -n 1` on `music.txt` and write what each command printed | `head -n 2 music/music.txt` → `"bigen"`, `"stop"`<br>`tail -n 1 music/music.txt` → `"stop"` |
| **Homework, Q 8** | Use `wc -l` to count the lines of each of your three title files | `wc -l books/books.txt` → `2 books/books.txt`<br>`wc -l movies/films.txt` → `2 movies/films.txt`<br>`wc -l music/music.txt` → `2 music/music.txt` |
| **Homework, Q 9** | Run `ls -la ~`. What are the files whose names start with a dot? Why do you think they are hidden? | The files are `.bashrc` and `.profile`.<br>They are hidden because they are configuration or system files, and hiding them prevents accidental modification. |
| **Homework, Q 10** | Use `man ls` to find which option sorts files by modification time. Write the option and test it. | The option is: `ls -lt` |
| **Homework, Q 11** | Explain in your own words the difference between `>` and `>>`, and between `rm` and `rmdir`. | `>` : writes to the file replacing the existing content.<br>`>>` : adds content to the end of the file without deleting the existing content.<br>`rm` : deletes a file.<br>`rmdir` : deletes an empty subfolder. |
| **Homework, Q 12** | Explore `/etc` with `ls /etc \| head -n 10`. List three names you see and guess what each might be for. | `adduser.conf`<br>`alternatives`<br>`apache2` |