# Instructor run sheet

## Before class

- Confirm the repository is public and the students can open it.
- Ask students to install Git, create a GitHub account and bring a text editor.
- Check Git authentication before the collaboration section. Use GitHub CLI login or an appropriate credential manager; do not distribute tokens.
- Have students use GitHub noreply author emails if they want privacy.
- Keep a terminal and the GitHub pull-request page visible. No application server or dependencies are required.

## Two-hour sequence

- 0–10: snapshots, Git versus GitHub, and the four locations.
- 10–30: local initialization and two commits.
- 30–45: status, diff, staged diff and history.
- 45–60: branch and local merge.
- 60–70: short break and authentication support.
- 70–95: fork, clone, recipe contribution and pull request.
- 95–110: review, merge, upstream sync and optional conflict demonstration.
- 110–120: safe undo, pair explanations and recap.

## Simple collaboration model

Students push to their own forks; only you need write access to this repository. Use unique filenames to avoid accidental conflicts during the first collaboration exercise. Merge a few pull requests live and let students fetch those changes.

## Optional intentional conflict (use a separate local scratch repository)

Start with a committed `menu.txt` containing `Dish: rice` on main. Create branch `dessert` and change that same line to `Dish: cake`; commit it. Switch back to main, change the same line to `Dish: soup`; commit it. Merge dessert into main. Both branches edited the same original line, so Git should request conflict resolution. Inspect `git status`, edit to the intended combined result, remove conflict markers, stage and commit. Explain that this is a human content decision, not a broken repository.

## Checks for understanding

Ask students to predict status before running it, explain why a new untracked file is not shown in ordinary git diff, and identify which repository each remote name refers to. Before merging a pull request, show the base and head repositories and branches.
