# Session 1 Reflection

## Q1 Why is commit history useful when maintaining software?
A commit history records every change with a message, an author and a date, so I can see what changed and why. For example, if a file in scm-lab-evidence suddenly stopped working, I could run `git log --oneline` to see my commits,and use `git diff` to find which one introduced the problem. I could then undo or fix only that change instead of searching through everything.

## Q2 Git vs GitHub
Git is the version control tool that runs on my computer. It created my local scm-lab-evidence repository, recorded my commits, and handled my branch and merge. GitHub is an online service that hosts Git repositories and adds collaboration features such as pull requests.

## Q3 Why use a branch and pull request instead of changing main directly?
Working on a branch keeps unfinished or broken changes away from main, which should always hold working code. A pull request lets changes be reviewed and checked before they are merged,so mistakes are caught early. This reduces the risk of breaking the main version of the project or overwriting a teammate's work. 

## Q4 Which commands changed only my computer, and which changed GitHub?
These commands changed only my computer: `git init`, `git add`, `git commit`,`git switch -c`, `git merge`, `git branch -d`, `git restore`,`git remote add origin`, `git clone` and `git pull`. The last two download from GitHub into my computer but do not change what is on GitHub. The only command that changed GitHub was `git push` (both the first `git push -u origin main` and the teammate's `git push`).

## Concept table
| Term | My definition |
|---|---|
| Repository | A project folder together with its full history of changes. |
| Working tree | The actual files I see and edit in the project folder. |
| Staging area | A list of changes I have chosen to include in the next commit. |
| Commit | A saved snapshot of the staged changes, with a message, author and date. |
| Branch | A movable pointer to a line of commits, used for parallel work. |
| Merge | Combining the work of two branches into one. |
| Remote | A copy of the repository on another server, such as origin on GitHub. |
| Push / Pull / Clone | Push uploads my commits to the remote; pull downloads and integrates new commits; clone copies a remote repository for the first time. |

