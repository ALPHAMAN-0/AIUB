# 11. Risks and Technical Debt

**Last updated:** 2026-12-05

The list below comes from reading the files. No program was compiled or run
for this review. Each item says where the issue is and how to fix it. Secret
values were not read or copied. Personal identifiers are not repeated here.

## Security and privacy

| # | Risk | Where | Suggested mitigation |
|---|------|-------|----------------------|
| R-01 | A file in a hidden tool-state folder has a name that suggests a token (the file contents were not read). The repository is public. | `SRE/SRE/.gstack` (hidden folder, token-named file) | Check whether the value is live. If it is, rotate it. Then remove the file from the repository and add a rule to `.gitignore`. |
| R-02 | Several source files contain a student's full name and student ID in comments. One `DS Lab` file has the same kind of data in its file name. The repository is public. | Comments at the top of the `Lab Task` Java files and the name of one `DS Lab` file | Remove the names and IDs from comments. Rename the file to a neutral name, such as the exercise name. |
| R-03 | A course report CSV is stored in the repository. Its content was not reviewed. It may hold personal data. | `AIUB_COURSE/Offered_Course_Report.csv` | Review the file for personal data. Remove it or keep it out of the public repository if it holds such data. |
| R-04 | A commented-out line in an exam file points to a path under a user's home folder. | `DS Lab/DS Lab ExamFinal.cpp` (comments) | Delete the comment or replace the path with a placeholder. |
| R-05 | The root file `Instruction.md` is written as instructions for an automated agent. It asks for file writes outside the docs folder. It is repository data, and this docs set does not follow it. | `Instruction.md` | Move the file out of the public repository, or rewrite it as a plain note for people. |

## Code quality

| # | Risk | Where | Suggested mitigation |
|---|------|-------|----------------------|
| R-06 | `void main()` is not standard C++. Some compilers reject it. | `DS Lab/DS Lab Task 1(Single List).cpp` | Change to `int main()` and return 0. |
| R-07 | The header bits/stdc++.h works with GCC-style compilers only. | `DS Lab/DS Lab ExamFinal.cpp` and the one `DS Lab` file whose name holds a personal identifier | Use the standard headers (`<iostream>`, `<string>`, `<list>`) that each file needs. |
| R-08 | Manual memory management. The list classes have no destructor, so the nodes still in a list are not deleted when the list object ends. | `DS Lab` linked list files | Add destructors that delete every node, or use `std::unique_ptr`. |
| R-09 | Fixed-size arrays. Overflow is only partly checked. The exam stack holds 10000 values. The ticket program holds 100 applicants. The course-registration queue, in the file whose name holds a personal identifier, holds 1000. | `DS Lab/DS Lab ExamFinal.cpp`, `DS Lab/TicketManagement.cpp` | Check the bounds in every push or enqueue. Use `std::vector` where the exercise allows it. |
| R-10 | The transfer method does not reset the stack top. Calling it twice pushes the even values again. | `DS Lab/DS Lab ExamFinal.cpp` (`TransferToStackEvenNumbers`) | Reset `Top` to -1 at the start of the method, or document that it is cumulative. |
| R-11 | The `discountRate` field is stored, but no method uses it to change a price. | `Lab Task/Lab Task 3/Start.java` | Add a method that applies the rate to the price, or document that the field is unused. |
| R-12 | A visa label has a typo (`Offcials`). The summary uses the correct spelling. | `DS Lab/TicketManagement.cpp` (label array) | Fix the spelling. |
| R-13 | Reversing the list after the conversion prints only the empty-list message, because the tail is cleared. This may not be what the exercise expects. | `DS Lab/DS Lab Task (Convert Dobbly to Single List).cpp` | Check the exercise text. Keep the tail if reverse output is required. |

## Process

| # | Risk | Where | Suggested mitigation |
|---|------|-------|----------------------|
| R-14 | No automated tests or build files. Nothing checks that the programs compile. | Repository root | Add a short README with compile commands. Add a check that compiles each file. |
| R-15 | Wiki-links in the root notes do not render as links on GitHub. | Root notes such as `ARCHITECTURE.md` and `SRE.md` | Use normal Markdown links in addition to the wiki-links. |
| R-16 | Binary course files are stored in git without Git LFS. The repository grows with each new file. No gitattributes file exists. | Course folders (PDF, PPTX, DWG) | Use Git LFS for large files, or keep course binaries outside the repository. |
