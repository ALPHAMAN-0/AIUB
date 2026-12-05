# 11. Risks and technical debt

This section lists the real risks and debt found by reading the files, highest priority first within each group. No program was compiled or run for this review. Secret values were not read or copied, and personal identifiers are not repeated here.

## Security and privacy

| # | Risk or debt | Evidence | Impact | Suggested mitigation |
|---|--------------|----------|--------|----------------------|
| R-01 | A file in a hidden tool-state folder has a name that suggests a session token. Its contents were not read. The repository is public. | `SRE/SRE/.gstack/terminal-internal-token` (tracked in git) | Possible live credential in a public repository | Check whether the value is live. If it is, rotate it. Then remove the file and add a rule to `.gitignore`. |
| R-02 | Several Java files have a student's full name and student ID in header comments. One `DS Lab` file name holds the same kind of data. The repository is public. | Header comments of the `Lab Task` Java files; the name of one `DS Lab` file (path withheld here) | Personal data is public | Remove the names and IDs from comments. Rename the file to a neutral name, such as the exercise name. |
| R-03 | A course report CSV is stored in the repository. Its content was not reviewed. It may hold personal data. | `AIUB_COURSE/Offered_Course_Report.csv` | Possible personal data in a public repository | Review the file. Remove it from the public repository if it holds such data. |
| R-04 | A commented-out line in one exam file contains a local user path. | `DS Lab/DS Lab ExamFinal.cpp` (comments) | Leaks a local folder name | Delete the comment or replace the path with a placeholder. |
| R-05 | `Instruction.md` is written as instructions for an automated agent. It asks for file writes outside the docs folder. It is repository data, and this docs set does not follow it. | `Instruction.md` | Confusing for readers; a tool might follow it | Move the file out of the public repository, or rewrite it as a plain note for people. |

## Code quality

| # | Risk or debt | Evidence | Impact | Suggested mitigation |
|---|--------------|----------|--------|----------------------|
| R-06 | `void main()` is not standard C++. Some compilers reject it. | `DS Lab/DS Lab Task 1(Single List).cpp` | The file may not build | Change to `int main()` and return 0. |
| R-07 | Two files use `bits/stdc++.h`, which works with GCC-style compilers only. | `DS Lab/DS Lab ExamFinal.cpp` and the multi-structure demo file in `DS Lab` (path withheld) | Portability limit | Use the standard headers that each file needs (`<iostream>`, `<string>`, `<list>`). |
| R-08 | Manual memory management. The list code has no destructor, so the nodes still in a list are not freed when the list object ends. | `DS Lab` list files; no `~` destructor exists in any `DS Lab` file | Memory leaks in longer runs | Add destructors that delete every node, or use `std::unique_ptr`. |
| R-09 | Fixed-size arrays with partial overflow checks. The exam stack holds 10000 values, the ticket program holds 100 applicants, and the course-registration queue holds 1000 entries. | `DS Lab/DS Lab ExamFinal.cpp`, `DS Lab/TicketManagement.cpp`, the multi-structure demo file | Overflow on larger input | Check the bounds in every push or enqueue. Use `std::vector` where the exercise allows it. |
| R-10 | The transfer method does not reset the stack top. Calling it twice pushes the even values again. | `DS Lab/DS Lab ExamFinal.cpp` (`TransferToStackEvenNumbers`) | Duplicate values on a second call | Reset `Top` to -1 at the start of the method, or document that it is cumulative. |
| R-11 | The `discountRate` field in each of `StoryBook` and `TextBook` is stored, but no method uses it to change a price. | `Lab Task/Lab Task 3/Start.java` | The exercise may be incomplete | Add a method that applies the rate to the price, or document that the field is unused. |
| R-12 | A visa label has a typo (`Offcials`). The summary uses the correct spelling. | `DS Lab/TicketManagement.cpp` (label array) | Cosmetic | Fix the spelling. |
| R-13 | After the conversion, the list tail is cleared, so reversing the list prints only the empty-list message. | `DS Lab/DS Lab Task (Convert Dobbly to Single List).cpp` | Output may not match the exercise | Check the exercise text. Keep the tail if reverse output is required. |

## Process

| # | Risk or debt | Evidence | Impact | Suggested mitigation |
|---|--------------|----------|--------|----------------------|
| R-14 | No automated tests or build files. Nothing checks that the programs compile. | Repository root | Broken files go unnoticed | Add a short README with compile commands. Add a check that compiles each file. |
| R-15 | Wiki-links in the root notes do not render as links on GitHub. | Root notes such as `ARCHITECTURE.md` and `SRE.md` | Links look like plain text | Use normal Markdown links in addition to the wiki-links. |
| R-16 | Binary course files are stored in git without Git LFS. The repository grows with each new file. No `.gitattributes` file exists. | Course folders (PDF, PPTX, DWG) | Slow clones over time | Use Git LFS for large files, or keep course binaries outside the repository. |
| R-17 | The Lab Task 5 folder has a handout and no Java file, so the expected work is not in the repository. | `Lab Task/Lab Task 5/OOP1_CLM_LT_5.pdf` | The exercise is missing | Add the solution file, or note that it is not part of the repository. |

**Evidence:** the files listed in each row; `docs/05-rtm/README.md`
