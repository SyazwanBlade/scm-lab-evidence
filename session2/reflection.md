# Session 2 Reflection

## Q1. How do Issues and pull requests together support change control?
First, with an Issue, if the code has a problem it is easier to record it and fix it immediately. For pull request, when I do a change, someone can check it first before it goes into main, so that everyone knows every change has a reason, and can check it. After that we can merge it if it's good. Then coworkers can see how the change is implemented and can comment on it. In my PR #2 I wrote Closes #1, so when it was merged, Issue #1 closed automatically.

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
Branch a and branch b both start at the same commit and change the same line differently. Git cant decide which one is correct, so a person must choose what to keep. For a team to reduce this problem, they should keep branches small and short lived and merge often so that they dont work on the same thing for long, or pull or update from main often before working.

## Q3. What would be lost if people merged straight into main without a pull request?
Bugs will go straight into main and can disturb production. There are no notes from coworkers, because if they notice a bug that needs fixing, they would comment on it in the pull request. There is no record of who checked the change, so if the product breaks, the one who made the bug can get away scot-free.
