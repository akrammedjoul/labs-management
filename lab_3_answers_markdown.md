# Linux & Shell Lab 3 — Answer Sheet (Part 0 to Homework)

**Name:** Medjouel Akram | **Group:** 03 | **Date:** 20 / 11 / 2026

---

## Part 0: Revision and setup (10 min)

| Reference | Question | Your answer |
| :--- | :--- | :--- |
| **Part 0, Q 1** | Write the word `hi` into a new file `a.txt` | `echo "hi" > a.txt` |
| **Part 0, Q 2** | Add the word `bye` to the end of `a.txt` | `echo "bye" >> a.txt` |
| **Part 0, Q 3** | Count how many lines of `log.txt` contain `ERROR`, with one command | `grep "ERROR" log.txt \| wc -l` |
| **Part 0, Q 4** | Make a file `run.sh` runnable, then run it | `touch run.sh`<br>`chmod +x run.sh`<br>`./run.sh` |
| **Part 0, Q 5** | Show how many items are in `/etc` using a pipe | `ls /etc \| wc -l` |

---

## Part 1: Process lifecycle (15 min)

| Reference | Question | Your answer |
| :--- | :--- | :--- |
| **Part 1, Q 1** | In the `ps -f` output, how does the PPID of the `ps` command compare with the PID of your shell? | `PPID(ps) = PID(shell)`<br>Example: `PPID(ps) = 2048`, `PID(shell) = 2048` |
| **Part 1, Q 2** | Which program is PID 1 on Ubuntu? | PID 1 is `systemd` |
| **Part 1, Q 3** | What do we call a process that has finished but whose parent has not yet read its exit status? Which letter does it show? | Zombie process — State letter: `Z` |
| **Part 1, Q 4** | What does the state letter `S` mean, and why are most processes in this state? | `S` means Sleeping; most processes are waiting for an event (such as user input, a timer, or network/I/O activity). |

---

## Part 2: Watching processes with ps, top and htop (25 min)

| Reference | Question | Your answer |
| :--- | :--- | :--- |
| **Part 2, Q 1** | Which command lists the processes of all users with their CPU and memory use? | `ps aux` |
| **Part 2, Q 2** | Which column of `ps aux` shows the process state? | `STAT` column (column 8) |
| **Part 2, Q 3** | Why does `ps aux \| grep sleep` also show a line for `grep`? | Because the `grep` command itself is a running process whose command line contains the word `"sleep"`. |
| **Part 2, Q 4** | In the `Tasks:` line of `top` on your machine, how many processes are running, sleeping, stopped and zombie? | `1 running, 213 sleeping, 0 stopped, 0 zombie` (varies by system) |
| **Part 2, Q 5** | Which key sorts `top` by memory? Which key quits it? | Sort by memory: `M` \| Quit: `q` |
| **Part 2, Q 6** | Which `htop` key shows the tree of parents and children? Which one quits? | Tree view: `F5` \| Quit: `F10` |
| **Part 2, Q 7** | Name two things `htop` offers that plain `top` does not at first glance. | 1. Interactive tree view and mouse/arrow scrolling<br>2. Color-coded CPU/memory bars and function-key menu |

---

## Part 3: Job control (25 min)

| Reference | Question | Your answer |
| :--- | :--- | :--- |
| **Part 3, Q 1** | What does the `&` at the end of a command do? | Runs the command in the background and returns the shell prompt immediately. |
| **Part 3, Q 2** | What is the difference between `Ctrl+C` and `Ctrl+Z`? | `Ctrl+C` terminates (stops) the foreground job; `Ctrl+Z` suspends (pauses) it so it can be resumed later. |
| **Part 3, Q 3** | Which state letter does `ps` show for a job stopped with `Ctrl+Z`? | `T` |
| **Part 3, Q 4** | Which command resumes stopped job number 2 in the background? Which brings it to the foreground? | Background: `bg %2`<br>Foreground: `fg %2` |
| **Part 3, Q 5** | How do you terminate job number 3? | `kill %3` |
| **Part 3, Q 6** | While `yes > /dev/null` runs, which process is at the top of `top`, and about how much `%CPU` does it use? | The `yes` process is at the top, using about `100%` of one CPU core. |

---

## Part 4: Automate it (30 min)

| Reference | Question | Your answer |
| :--- | :--- | :--- |
| **Part 4, Q 1** | Why does `name = "Ali"` fail, while `name="Ali"` works? | In shell syntax, spaces around `=` cause the shell to treat `name` as a command rather than a variable assignment. |
| **Part 4, Q 2** | What does `$1` contain when you run `./greet.sh Sara`? | `Sara` |
| **Part 4, Q 3** | What does `$(date +%H:%M)` do? | Executes `date +%H:%M` and substitutes the current time (`HH:MM`) into the command or string. |
| **Part 4, Q 4** | What does `echo $?` print after a successful command? After `pgrep -x nosuchproc`? | After a successful command: `0`<br>After `pgrep -x nosuchproc` (not found): `1` |
| **Part 4, Q 5** | Which command shows the free disk space in human-readable units? | `df -h` |
| **Part 4, Q 6** | Which command creates a compressed archive `backup.tar.gz` of the folder `data`? | `tar -czf backup.tar.gz data` |
| **Part 4, Q 7** | Which command lists the content of `backup.tar.gz` without extracting it? | `tar -tzf backup.tar.gz` |

---

## Part 5: Mini challenge (15 min)

| Reference | Question | Your answer |
| :--- | :--- | :--- |
| **Part 5, Task 1** | Start two background jobs: `sleep 500 &` and `yes > /dev/null &`. Check them with `jobs`. | `sleep 500 &`<br>`yes > /dev/null &`<br>`jobs` |
| **Part 5, Task 2** | Use `ps` to find the PID and the state letter of the `yes` process. Write them down. | `ps -o pid,stat,cmd -C yes`<br>Example: `PID = 934`, `State = R` |
| **Part 5, Task 3** | Run `./monitor.sh yes` and write what it prints. | `yes is running` |
| **Part 5, Task 4** | Bring `yes` to the foreground, suspend it with `Ctrl+Z`, check that its state is now `T`, then send it back to the background with `bg`. | `fg %2`<br>`Ctrl+Z`<br>`ps -o pid,stat,cmd -C yes`<br>`bg %2` |
| **Part 5, Task 5** | Kill both jobs with `kill`. Prove they are gone with `jobs` and with `./monitor.sh yes`. | `kill %1 %2`<br>`jobs`<br>`./monitor.sh yes` |

---

## Homework: Process Detective

| Reference | Question | Your answer |
| :--- | :--- | :--- |
| **Homework, Q 1** | Run `echo $$` and `echo $PPID`. Write both numbers. Then run `ps -p $PPID -o comm=` and write the name of your shell's parent. | `echo $$` → `918`<br>`echo $PPID` → `917`<br>`ps -p $PPID -o comm=` → `mintty` (or terminal emulator) |
| **Homework, Q 2** | Run `ps aux --sort=-%mem \| head -n 6`. Write the names of the 5 processes that use the most memory. | Top 5 memory processes (example output): `winword`, `explorer`, `searchapp`, `dwm`, `memory compression` |
| **Homework, Q 3** | Count the processes on your system with `ps aux \| wc -l`. Subtract 1 for the header line and write the number. | Total lines minus 1 header line (example: `4`) |
| **Homework, Q 4** | Start `top` and copy the numbers of its `Tasks:` line (total, running, sleeping, stopped, zombie). Quit with `q`. | `Tasks: 3 total, 1 running, 2 sleeping, 0 stopped, 0 zombie` |
| **Homework, Q 5** | Start `htop`, press `F5` for the tree view, and write the chain of parents from `systemd` down to your `htop`. Quit with `F10`. | `systemd` → `terminal/mintty` → `bash` → `htop` |
| **Homework, Q 6** | Start `sleep 120 &` three times. Show the list of jobs, kill only job number 2, then show the list again. | `sleep 120 &` (x3)<br>`jobs`<br>`kill %2`<br>`jobs` |
| **Homework, Q 7** | Start `sleep 200` in the foreground, suspend it, resume it in the background, bring it back to the foreground, and stop it. Write the commands and keys you used, in order. | 1. `sleep 200`<br>2. `Ctrl+Z`<br>3. `bg`<br>4. `fg`<br>5. `Ctrl+C` |
| **Homework, Q 8** | Write a script `procinfo.sh` that takes a process name as argument. If running, print `NAME is running (PID: first_pid_found)`; otherwise `NAME is not running`. No argument prints usage. Make executable and test. | `#!/bin/bash`<br>`if [ $# -eq 0 ]; then`<br>`  echo "Usage: $0 process_name"`<br>`  exit 1`<br>`fi`<br>`name=$1`<br>`pid=$(pgrep -x "$name" \| head -n 1)`<br>`if [ -n "$pid" ]; then`<br>`  echo "$name is running (PID: $pid)"`<br>`else`<br>`  echo "$name is not running"`<br>`fi`<br>`chmod +x procinfo.sh`<br>`./procinfo.sh bash`<br>`./procinfo.sh nosuchproc` |
| **Homework, Q 9** | Run `df -h /` and write the percentage used. Run `du -sh ~` and write the size of your home folder. | `df -h /` usage: `45%` (varies)<br>`du -sh ~` size: `101K` (varies) |
| **Homework, Q 10** | Create a folder `homework3` with 3 text files. Archive it as `homework3.tar.gz`, list the archive, delete the folder, extract the archive, and prove with `ls` that the files are back. | `mkdir homework3`<br>`touch homework3/a.txt homework3/b.txt homework3/c.txt`<br>`tar -czf homework3.tar.gz homework3`<br>`tar -tzf homework3.tar.gz`<br>`rm -r homework3`<br>`tar -xzf homework3.tar.gz`<br>`ls homework3` |
| **Homework, Q 11** | What is a zombie process? Why can you not remove it by killing it? | A zombie process has already terminated, so it cannot be killed; it remains in the process table until its parent reads its exit status. |
| **Homework, Q 12** | Explain the difference between `Ctrl+C` and `Ctrl+Z`, and between `bg` and `fg`. | `Ctrl+C` stops a foreground job; `Ctrl+Z` pauses it.<br>`bg` resumes a paused job in the background; `fg` brings a job to the foreground. |
| **Homework, Q 13** | Describe the lifecycle of a process using the words `fork`, `running`, `sleeping` and `terminated`. | A process is created via `fork`, moves between `running` and `sleeping` states while executing or waiting for events, and ends in the `terminated` state. |