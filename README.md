# Shell Scripting

A **practice set of Bash scripts**, numbered from first commands to functions. Each file is one topic: variables, input, conditions, files, arithmetic, loops, arrays, and scope.

Bash · Linux shell · practice notes in the scripts themselves

[![Bash](https://img.shields.io/badge/Shell-Bash-4EAA25?logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)
[![Linux](https://img.shields.io/badge/OS-Linux-FCC624?logo=linux&logoColor=black)](https://www.linux.org/)

---

## Topics covered

| # | Topic | Script |
| --- | --- | --- |
| 00 | Where Bash lives (`which bash`, `/etc/passwd`) | `00_quick_commands.txt` |
| 01 | Shebang, comments, `echo`, `$BASH_VERSION` | `01_Introduction.sh` |
| 02 | System variables vs user variables, quoting, case sensitivity | `02_Variables.sh` |
| 03 | `read`, `-p`, silent `-s`, arrays with `-a`, `$REPLY` | `03_User_input.sh` |
| 04 | Positional parameters `$0`–`$n`, `$#`, `$*`, `$@` | `04_Arguments_to_file.sh` |
| 05 | `if` / `elif` / `else`, numeric and string tests, `[ ]` vs `[[ ]]` vs `(( ))` | `05_If_Else_condition.sh` |
| 06 | File tests: `-e`, `-f`, `-s`, `-d`, `-b`, `-c` | `06_File_test_operator.sh` |
| 07 | Write permission `-w` and append with `cat >>` | `07_Append_file_data.sh` |
| 08 | Logical AND: `&&`, `-a`, and `[[ ]]` | `08_Logical _AND_operator.sh` |
| 09 | Logical OR: `\|\|`, `-o`, and `[[ ]]` | `09_Logical_OR_Operator.sh` |
| 10 | Integer math with `$(( ))` and `expr` | `10_Arithmatic_operators.sh` |
| 11 | Floating point with `bc` (`scale`, `sqrt`, power) | `11_Floating_point_arithmatics.sh` |
| 12 | `case` / `esac` and character classes `[a-z]`, `[0-9]`, `?`, `*` | `12_Switch_case_statement.sh` |
| 13 | Indexed arrays: `${arr[@]}`, indices, length, `unset` | `13_Arrays.sh` |
| 14 | `while` loops, `[ ]` and `(( ))` forms | `14_While_loop.sh` |
| 15 | `sleep` and starting a terminal in the background | `15_Sleep_Open_terminal.sh` |
| 16 | Read a file: redirection, pipe, and `IFS` | `16_Read_file_content.sh` |
| 17 | `until` loops | `17_Untill_loop.sh` |
| 18 | `for` loops: lists, ranges, C-style, globs, command lists | `18_FOR_Loop.sh` |
| 19 | `select` menus, including `select` plus `case` | `19_Select_Loop.sh` |
| 20 | `break` and `continue` | `20_Break_Continue.sh` |
| 21 | Functions, both syntaxes, and passing arguments | `21_Functions.sh` |
| 22 | `local` vs global variables | `22_Local_Variables.sh` |

`test.txt` is the sample file read by `16_Read_file_content.sh`.

---

## Why this repo

These scripts are a personal Bash notebook. Comments sit next to the commands, and a few lines are written to fail on purpose so the error is visible (a variable name starting with a digit, an unquoted string with spaces, `$var` versus `$VAR`).

The set is the Bash you use before bigger automation: read input, branch, walk files, and wrap repeated steps in a function.

---

## Quick start

Use **Bash** (Linux, macOS, WSL, or Git Bash). These files are not PowerShell.

```bash
git clone https://github.com/avinashdhakne/Shell-Scripting.git
cd Shell-Scripting
chmod +x *.sh
bash 01_Introduction.sh
```

Examples:

```bash
bash 04_Arguments_to_file.sh one two three
bash 12_Switch_case_statement.sh car
bash 16_Read_file_content.sh
```

`06` and `07` ask for a file name. `07` appends what you type until Ctrl+D, and only if that file is writable. `11` needs `bc` installed.

`18_FOR_Loop.sh` lists `/e/Coding/*`. Change that path to a directory on your machine before you rely on that loop.

---

## Project structure

```text
Shell-Scripting/
├── 00_quick_commands.txt
├── 01_Introduction.sh
├── …
├── 22_Local_Variables.sh
└── test.txt
```

Suggested order is the numeric prefix.

---

## What this practice demonstrates

- Reading and writing Bash without a framework
- The difference between `[ ]`, `[[ ]]`, and `(( ))`
- File tests and safe appends
- Integer versus floating-point arithmetic
- Loops you actually meet in admin scripts: `while`, `until`, `for`, `select`
- Functions and `local` scope

---

## Author

**Avinash Dhakne**  
GitHub: [@avinashdhakne](https://github.com/avinashdhakne)

---

## License

No license file is currently attached. Add an **MIT** (or similar) `LICENSE` if you want others to reuse the practice scripts.
