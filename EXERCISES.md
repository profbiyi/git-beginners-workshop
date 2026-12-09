# Follow-along exercises

Replace placeholders such as `YOUR-USERNAME` and `YOUR-HANDLE` before running commands. Do not type the surrounding angle brackets when you see placeholders elsewhere.

## 1. Warm-up: create a repository locally (15 minutes)

In a terminal, choose a folder where you keep practice projects:

```sh
git --version
mkdir my-first-recipe
cd my-first-recipe
git init -b main
```

Configure an author name and email if Git has not been configured. These commands apply only to this repository. Use your actual GitHub noreply address from GitHub Settings → Emails if you do not want your personal email in commits:

```sh
git config user.name "Your classroom handle"
git config user.email "YOUR-GITHUB-NOREPLY-ADDRESS"
```

Create `README.md` in your editor and write a recipe title. Save it, then:

```sh
git status
git add README.md
git diff --staged
git commit -m "Add recipe title"
```

Add three ingredients and save. Before staging, inspect what changed:

```sh
git diff
git add README.md
git diff --staged
git commit -m "Add recipe ingredients"
git log --oneline
```

Checkpoint: two commits, and `git status` reports a clean working tree.

## 2. Branch and merge locally (15 minutes)

```sh
git switch -c add-method
```

Add preparation instructions to your README and save:

```sh
git diff
git add README.md
git commit -m "Add cooking method"
git switch main
git merge add-method
git log --oneline --graph --all
```

A fast-forward merge is normal here: main had no competing commits.

## 3. Connect to our shared class (25 minutes)

Open the instructor's repository on GitHub and click **Fork**. Create a fork under your own account, then copy YOUR fork's HTTPS clone URL from the green **Code** button.

Return to the parent folder of your warm-up repository, then clone YOUR fork:

```sh
cd ..
git clone https://github.com/YOUR-USERNAME/git-beginners-workshop.git
cd git-beginners-workshop
```

Configure your author identity here too if necessary; the warm-up's local settings do not carry over. Then:

```sh
git remote -v
git switch -c recipe/YOUR-HANDLE
```

Copy `recipes/TEMPLATE.md` in your editor to `recipes/YOUR-HANDLE-dish.md`. Fill in its title, ingredients and method. Keep the template and other students' files unchanged.

```sh
git status
git diff
git add recipes/YOUR-HANDLE-dish.md
git diff --staged
git commit -m "Add my recipe"
git push -u origin recipe/YOUR-HANDLE
```

GitHub may ask you to authenticate. Use your own account; never share credentials with the class. Your GitHub account password is not a Git HTTPS token.

Open the link GitHub shows after pushing, or use **Contribute → Open pull request** on your fork. Check the destination: the instructor's repository, branch `main`. Check the source: YOUR fork and YOUR recipe branch. Give the pull request a clear title and explain what you added.

## 4. Review and synchronize (15 minutes)

Review another student's pull request in GitHub. Read its **Files changed** tab and explain the change to your partner. The instructor will merge selected pull requests.

Add the instructor's repo as `upstream` once:

```sh
git remote add upstream https://github.com/profbiyi/git-beginners-workshop.git
git switch main
git fetch upstream
git merge --ff-only upstream/main
git push origin main
```

Start new work on a new branch from this updated main. Keep direct edits off main so synchronization can fast-forward. If Git says branches diverged, stop and ask the instructor; do not force-push.

## 5. Safe undo (10 minutes)

On your own exercise branch, make a throwaway edit to YOUR recipe. Inspect it before discarding:

```sh
git diff
git restore recipes/YOUR-HANDLE-dish.md
```

`git restore` discards unstaged changes in that file. Only use it when those edits can be lost.

Make a new edit, stage it, then unstage it without discarding the content:

```sh
git add recipes/YOUR-HANDLE-dish.md
git restore --staged recipes/YOUR-HANDLE-dish.md
git status
```

For shared commits, the instructor will demonstrate `git revert COMMIT_HASH`, which creates a new reversing commit rather than rewriting history.

## Explain after each command

- Did the working directory, staging area, local history, or remote change?
- Which branch am I on?
- What do I expect `git status` to show?
