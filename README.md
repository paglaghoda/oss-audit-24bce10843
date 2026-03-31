# OSS Audit — Git
### Omkar | 24bce10843 | Open Source Software | VIT Bhopal

---

## What this is

This is my capstone project for the Open Source Software course. I picked Git as my software. Not because it was the easiest option on the list, honestly there were easier ones, but because I actually use it and I wanted to understand why it exists, not just how it works.

The project has two parts. A written report covering the philosophy, license, linux footprint, ecosystem and a comparison with proprietary alternatives. And five shell scripts that demonstrate practical linux skills.

---

## Software chosen

**Git** — version control system, GPL v2 licensed, originally written by Linus Torvalds in 2005

---

## Scripts — what each one does

### script1_system_identity.sh
Prints a formatted welcome screen for the system. Shows the linux distro name, kernel version, current user, home directory, uptime and date/time. Also prints a note about which open source license covers the OS. Concepts used: variables, command substitution, echo formatting, reading from /etc/os-release.

**Screenshot of output:**

![alt text](image.png)
---

### script2_package_inspector.sh
Checks if git is installed on the system using dpkg or rpm depending on what's available. If found, prints version, maintainer and homepage. Then uses a case statement to print a short philosophy note about the package. Falls back gracefully if neither package manager finds it. Concepts used: if-else, case statement, dpkg/rpm, grep with pipe.

**Screenshot of output:**

![alt text](image-1.png)

---

### script3_disk_auditor.sh
Loops through five important directories (/etc, /var/log, /home, /usr/bin, /tmp) and prints permissions, owner, group and disk usage for each. Then separately checks for .gitconfig in the home directory and reports its permissions and size, with a note about why that file matters for security. Concepts used: for loop, ls -ld, du, awk, conditional checks.

**Screenshot of output:**

![alt text](image-2.png)

---

### script4_log_analyzer.sh
Takes a log file path as argument, defaults to searching for "error" if no keyword is passed. Reads the file line by line and counts keyword matches. Has a retry loop if the file isn't found, gives up after 3 attempts and suggests common log locations. Prints the last 5 matching lines at the end. Concepts used: while read loop, if-then, counter variables, command line arguments, retry logic.

**Screenshot of output:**

![alt text](image-3.png)

---

### script5_manifesto_generator.sh
Asks three questions interactively, tool you use everyday, what freedom means to you in one word, and something you'd build and share. Takes those answers and generates a personalised open source philosophy paragraph, writes it to a .txt file named after the current user. Concepts used: read for input, string building, file writing with > and >>, date command, cat to display output.

**Screenshot of output:**

![alt text](image-4.png)

---

## How to run these on Linux

Clone the repo first:
```bash
git clone https://github.com/omkar24bce10843/oss-audit-24bce10843
cd oss-audit-24bce10843
```

Make all scripts executable:
```bash
chmod +x script1_system_identity.sh
chmod +x script2_package_inspector.sh
chmod +x script3_disk_auditor.sh
chmod +x script4_log_analyzer.sh
chmod +x script5_manifesto_generator.sh
```

Run them one by one:
```bash
./script1_system_identity.sh
./script2_package_inspector.sh
./script3_disk_auditor.sh
./script4_log_analyzer.sh /var/log/syslog error
./script5_manifesto_generator.sh
```

Script 4 needs a log file path as first argument. Second argument is the keyword, default is "error" if you dont pass anything. If the file doesn't exist it'll ask you to enter a valid path, max 3 retries.

Script 5 is interactive, it'll prompt you with three questions. Just type your answers and press enter.

---

## Dependencies

Nothing unusual. All standard linux utilities.

- bash (obviously)
- git (for script 2 to actually find the package)
- dpkg or rpm (script 2 uses whichever is available)
- Standard coreutils: uname, whoami, uptime, date, du, ls, grep, awk, cut, tail

Tested on Ubuntu 22.04. Should work on any debian based distro without changes. On rpm based systems like Fedora script 2 will automatically fall back to rpm -qi instead of dpkg.

---

## Repo structure
```
oss-audit-24bce10843/
├── script1_system_identity.sh
├── script2_package_inspector.sh
├── script3_disk_auditor.sh
├── script4_log_analyzer.sh
├── script5_manifesto_generator.sh
└── README.md
```

Report is submitted separately on VITyarthi portal as required as well.

---

*24bce10843 | VIT Bhopal | OSS NGMC*