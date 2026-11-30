# Session 1 Reflection

## Q1. Why is a commit history useful when maintaining software?
A commit history shows every change made to the project, who made it and when. If a bug appears, I can go through the commits one by one to find which change caused it. For example, in my scm-lab-evidence repo, if the README suddenly looked wrong, I could check commit 8f3b001 "Add student name to README" to see what was changed in that file. I can also go back to an older commit if a new change breaks something.

## Q2. Difference between Git and GitHub
Git is the program on my computer that tracks changes in my project. GitHub is a website that stores Git repositories online so other people can see them and work on them. I made scm-lab-evidence with git init and made my commits on my own computer first, without GitHub. Only after that I pushed it to GitHub. The skills-introduction-to-github repo was done fully on GitHub in the browser, where I used things like pull requests that only GitHub has.

## Q3. What risk does working on a branch + pull request reduce?
It reduces the risk of breaking the main branch with a change that is wrong or not finished. In the exercise I made my changes on my-first-branch, so main stayed the same until I merged. The pull request (PR #3) let me see the changes first before they went into main. In a team, other people can also review the pull request and catch mistakes before merging.

## Q4. Which commands changed only my computer, and which changed GitHub?
Commands like git init, git add, git commit, git switch, git merge, git branch -d and git restore only changed my computer. git clone and git pull also only changed my computer, because they download from GitHub into my folder. Only git push changed GitHub, because it uploads my commits to the remote. In the GitHub Skills exercise, creating the branch, the commit and merging the pull request in the browser also changed GitHub directly.

## Concept table

| Term | Your definition in one sentence |
|---|---|
| Repository | place to save your project, on your computer or online, that you can track its history of saved versions. |
| Working tree (working directory) | the files in your project folder that you can see and edit right now. |
| Staging area (index) | A stage where you choose what to include in the next commit. |
| Commit | A save point of project files in a specific time. |
| Branch | A pointer to your commits so that you can work on something separately without disturbing the main branch. |
| Merge | combining commit from one branch into other branch. |
| Remote | Online repositories, such as on github and bitbucket. |
| Push / Pull / Clone | Push is putting your local commit into the remote, pull is taking the commits from the remote and merge into your local branch, clone is making a full local copy of a remote repo for the first time. |
