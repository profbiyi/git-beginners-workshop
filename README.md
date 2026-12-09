# Git class

A shared repository for practising Git together.

## Branches

- `develop`: shared class work.
- `main`: reviewed work, ready to release.

Clone this repository after accepting your collaborator invitation:

```sh
git clone https://github.com/profbiyi/git-beginners-workshop.git
cd git-beginners-workshop
git switch develop
```

Before editing, sync with the class:

```sh
git pull --ff-only origin develop
```

Make a change, inspect it, and save it:

```sh
git status
git diff
git add YOUR_FILE
git diff --staged
git commit -m "Describe your change"
git push origin develop
```

Replace `YOUR_FILE` with your file's name. If another student pushed first and your push is rejected, stop and resolve the history together; do not force-push.

To release the class work, open a pull request with **base: main** and **compare: develop**. One approving review from another collaborator is required before merging. New commits dismiss previous approvals. Review conversations must be resolved. Direct pushes, force pushes and deletion of main are blocked, including for administrators under the current protection settings.

A pull request author cannot approve their own pull request. Approval allows a collaborator to merge; it does not merge automatically.
