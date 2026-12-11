# Linux & Shell Lab 2 — Answer Sheet (Part 0 to Homework)

**Name:** AKRAM MEDJOUEL | **Group:** 03 | **Date:** 30 / 10 / 2026

---

## Part 0: Recap and setup (10 min)

| Reference | Question | Your answer |
| :--- | :--- | :--- |
| **Part 0, Q 1** | Show the folder you are in | `pwd` |
| **Part 0, Q 2** | Create a folder called `lab2` | `mkdir lab2` |
| **Part 0, Q 3** | Write the word `hi` into a new file `a.txt` | `echo "hi" > lab2/a.txt` |
| **Part 0, Q 4** | Add the word `bye` at the end of `a.txt` | `echo "bye" >> lab2/a.txt` |

---

## Part 1: Wildcards (15 min)

| Reference | Question | Your answer |
| :--- | :--- | :--- |
| **Part 1, Q 1** | Which command lists only the JPEG pictures? | `ls *.jpeg` |
| **Part 1, Q 2** | Why does `ls photo?.jpg` show `photo1.jpg` but not `photo.png`? | `?` matches exactly one character between `photo` and `.jpg`, whereas `photo.png` has no character there and ends with `.png`. |
| **Part 1, Q 3** | Which command lists `report1.txt` and `report3.txt` but not `report2.txt`? | `ls report[13].txt` |

---

## Part 2: Searching inside files with grep (20 min)

| Reference | Question | Your answer |
| :--- | :--- | :--- |
| **Part 2, Q 1** | How many lines in `log.txt` contain `WARNING`? | `grep "WARNING" log.txt \| wc -l` |
| **Part 2, Q 2** | Write a command that shows the lines NOT containing `ERROR` | `grep -v "ERROR" log.txt` |
| **Part 2, Q 3** | What does `grep -i error log.txt` show that `grep error log.txt` does not? | `grep -i` performs a case-insensitive search (matching `error`, `ERROR`, `Error`, etc.), whereas `grep error` matches only lowercase `"error"`. |

---

## Part 6: Mini challenge (15 min)

| Reference | Question | Your answer |
| :--- | :--- | :--- |
| **Part 6, Task 1** | In `~/lab2`, create a file `scores.txt` containing these five lines, one per line: `ali 12`, `sara 15`, `ali 18`, `sara 9`, `ali 14` (hint: `printf`). | `printf "ali 12\nsara 15\nali 18\nsara 9\nali 14\n" > ~/lab2/scores.txt` |
| **Part 6, Task 2** | Show only the lines of `ali` and count them. | `grep "ali" ~/lab2/scores.txt \| wc -l` |
| **Part 6, Task 3** | Show the names only (first field), sorted, with a count for each name. | `cut -d ' ' -f1 ~/lab2/scores.txt \| sort \| uniq -c` |
| **Part 6, Task 4** | Create a script `count.sh` that prints the number of lines of `scores.txt`, using `wc -l scores.txt`. Make it executable and run it. | `printf "#!/bin/bash\nwc -l ~/lab2/scores.txt\n" > ~/lab2/count.sh`<br>`chmod +x ~/lab2/count.sh`<br>`~/lab2/count.sh` |
| **Part 6, Task 5** | Run `find ~/lab2 -name "*.sh"` and check that your script appears. | `find ~/lab2 -name "*.sh"`<br>Output includes: `~/lab2/count.sh` |

---

## Homework: Server Detective

| Reference | Question | Your answer |
| :--- | :--- | :--- |
| **Homework, Q 1** | Create a folder `~/detective`. | `mkdir ~/detective` |
| **Homework, Q 2** | Inside it, create `access.log` with at least 10 lines (`user`, `action`: login/logout/download, `file` or `none`), using at least 3 users with repeats. | `printf "ali login none\nsara download report.pdf\nali download notes.txt\nkhaled login none\nsara logout none\nali download picture.png\nkhaled download file.zip\nsara login none\nali logout none\nkhaled logout none\n" > ~/detective/access.log` |
| **Homework, Q 3** | Create five empty files: `a1.log`, `a2.log`, `a3.log`, `b1.log`, `b2.log`. | `touch ~/detective/a1.log ~/detective/a2.log ~/detective/a3.log ~/detective/b1.log ~/detective/b2.log` |
| **Homework, Q 4** | List only `a1.log`, `a2.log` and `a3.log` (not `access.log`) using one wildcard. | `ls ~/detective/a?.log` |
| **Homework, Q 5** | Show all lines of `access.log` that contain the word `download`, and count them. | `grep "download" ~/detective/access.log`<br>`grep "download" ~/detective/access.log \| wc -l` |
| **Homework, Q 6** | Show all lines of one user of your choice. | `grep "ali" ~/detective/access.log` |
| **Homework, Q 7** | Show how many times each user appears, sorted from most to least active (hint: `cut`, `sort`, `uniq -c`, `sort -nr`). | `cut -d ' ' -f1 ~/detective/access.log \| sort \| uniq -c \| sort -nr` |
| **Homework, Q 8** | Show how many lines do not contain `login`. | `grep -v "login" ~/detective/access.log \| wc -l` |
| **Homework, Q 9** | Find every `.log` file inside `~/detective` with `find`. | `find ~/detective -name "*.log"` |
| **Homework, Q 10** | Make `access.log` readable and writable only by you (`600`). Show the proof with `ls -l`. | `chmod 600 ~/detective/access.log`<br>`ls -l ~/detective/access.log` |
| **Homework, Q 11** | Write a script `report.sh` that prints the number of lines of `access.log`. Make it executable and run it. | `printf "#!/bin/bash\nwc -l ~/detective/access.log\n" > ~/detective/report.sh`<br>`chmod +x ~/detective/report.sh`<br>`~/detective/report.sh` |
| **Homework, Q 12** | Run `ls -l` on the folder and copy the line for `report.sh` into your answers. | `ls -l ~/detective \| grep report.sh` |
| **Homework, Q 13** | What is the difference between `*` and `?` in a wildcard? | `*` matches zero or more characters of any kind;<br>`?` matches any single character. |
| **Homework, Q 14** | Why do you need to run `sort` before `uniq`? | `uniq` only merges adjacent identical lines; sorting first groups identical lines together so `uniq` can count/deduplicate them accurately. |
| **Homework, Q 15** | What does the permission string `-rwxr-x---` allow for the owner, the group and others? | **Owner:** read, write, execute (`rwx`)<br>**Group:** read, execute (`r-x`)<br>**Others:** no permissions (`---`) |