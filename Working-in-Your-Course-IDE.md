# Working in Your Course IDE

Module Four uses VS Code to work with Markdown, pseudocode, and optional Python/test files.

> This page explains the tools. Use the top-level repository README for the current step-by-step workflow and commands.

Repository README:

https://github.com/GC-STEM/it140-m4-assignment

## Work in the Local Clone of Your Personal Repository

The public `GC-STEM/it140-m4-assignment` repository is the course template.

The root README tells you how to create a **personal private GitHub repository** and local clone. Open the local clone of your personal repository in VS Code, normally:

`~/Repos/it140-m4-assignment`

Do not edit the public course template. Do not use GitHub's **Fork** or **Use this template** buttons.

See [[Git and GitHub During the Assignment]].

## Open the Whole Repository Folder

Open the complete `it140-m4-assignment` folder in VS Code so the Explorer shows the repository structure and VS Code can apply the repository's workspace settings and extension recommendations.

Important files include:

* `hilow_game_sdw.md` — optional working notes
* `analysis/` — requirements and Analyze guidance
* `design/hilow_game.pseudo` — graded pseudocode
* `src/hilow_game.py` — optional Python practice
* `tests/` — optional testing practice

## Workspace Trust and Restricted Mode

If you completed Module One setup, your course `Repos` folder should normally already be trusted.

If VS Code opens the repository in **Restricted Mode**:

1. Follow the Workspace Trust directions in the current root README.
2. Trust the course `Repos` folder rather than only this one assignment folder.
3. Confirm that Restricted Mode is no longer active before relying on course extensions or workspace settings.

## Windows: Use Git Bash for README Bash Blocks

On Windows, run root-README command blocks labeled `bash` in **Git Bash**, not PowerShell or Command Prompt.

The exact commands remain in the root README so the same tested workflow can be used across the supported environments.

## Pseudocode

The graded file is:

`design/hilow_game.pseudo`

The course pseudocode extension provides syntax highlighting so sequence, branching, and loop structure are easier to read.

Pseudocode is a design representation, not executable Python. Follow the current Design README, Guidelines and Rubric, and sample output rather than trying to run the `.pseudo` file.

## Markdown and Reference Documents

The repository uses Markdown for README files, the SDW, and technical documents.

Use Markdown Preview when you want a formatted reading view. Side-by-side views can help you compare the assignment requirements, your working notes, and your pseudocode.

## Optional Python Practice

After the graded pseudocode is complete, you may continue into optional Construct and Test practice using:

`src/hilow_game.py`

The optional Python file is not the graded Module Four deliverable.

## Recommended Extensions

The repository includes `.vscode/extensions.json` recommendations for course-supported tools such as:

* Pseudocode support
* Markdown tools
* Pylance and Python support
* Ruff
* Python Debugger and Python Environments
* Code Spell Checker

If expected extensions appear unavailable, first verify Workspace Trust and your Module One course IDE setup.

## Integrated Terminal and Source Control

The root README provides the supported Git workflow for saving progress and synchronizing your personal repository.

A useful distinction is:

> **Save** updates the file on your current device.  
> **Commit** records selected changes in local Git history.  
> **Push** sends committed changes to your personal GitHub repository.

## GitHub Actions Is Separate from VS Code

After you push changes, GitHub runs **IT 140 Checks** online.

For Module Four, the student-facing check is:

> **Assignment artifact check**

You review it in the **Actions** tab of your personal GitHub repository. It is separate from VS Code's editor warnings and optional Python test output.

See [[Testing and Debugging]].

## If the IDE Is Not Working

If Python, Git, GitHub CLI, VS Code, or course extensions are missing or broken across course repositories, return to Module One setup support:

https://github.com/GC-STEM/it140-m1-setup-tasks/wiki/Setup-Problems-and-Support

For a problem specific to this repository, see [[Assignment Problems and Support]].
