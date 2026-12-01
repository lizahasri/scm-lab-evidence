# Reflection

## Q1. How do Issues and pull requests together support change control?
The Issue records why a change is needed and what counts as done. The pull request carries the actual change and the review discussion. By writing "Closes #1" in the PR, the merged change is linked back to its reason, and the issue closes automatically when the PR reaches main. This gives a clear record from request to result.

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
branch-a and branch-b both started from the same commit and changed the same line in conflict-demo.md, one to staging and one to production. Git could not decide which was correct, so I had to choose the final content myself. A team can reduce this by keeping branches short, pulling from main often, and avoiding two people editing the same lines at the same time. Talking about who is working on which file also helps.

## Q3. What would be lost if people merged straight into main without a pull request?
There would be no review, so mistakes could reach main without anyone checking them. The link between the change and its issue would also be lost, so nobody could tell why it was made. The discussion and approval history in the PR would be missing too, which means less evidence of how the change was controlled.