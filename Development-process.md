## Github
Before any work, whether it reqires coding on not, first create an issue. It will be attached to [dev project](https://github.com/IGalat/probabilistic-mind/projects/1).
When you know you'll work on it sometime soon, assign yourself and it'll move to To Do; when you start it, move it to In Progress; when done, to Test/Review; and whoever accepts it moves it to Done.

### Naming
Git branches should be named NUMBER_OF_ISSUE-some-text, e.g. branch: "27-app-tutorial".
Commit names should contain #NUMBER_OF_ISSUE with spaces between it and text: "started making #27 app tutorial".

### Content of the issue
When making the issue, sometimes everything is obvious and nothing requires description, other than general situation. But sometimes you need to describe test steps, docs that should be updated or other additional work outside of coding. The docs/others can be done before closing the task.

### Review/Test order
If the task doesn't require coding, it skips test phase, and if it's also small, review phase.
When there are no more than 2 people working on the task, it's better to test first because you don't know how the code is written and might have a different approach then the assignee.

<details>
  <summary>In this case make sure to checkout dev into feature branch before putting it to test.</summary>
From feature branch:

```
git merge origin/dev
```
or

```
git checkout dev 
git pull 
git checkout 27-app-tutorial
git merge dev
```
or use IDE merge.
</details>


Otherwise, review and merge first, and let the 3rd person test.

### Documentation
We don't make a spaceship, so don't bother describing simple things that can be learned from the code. Some features will require docs still.

### Unit tests
Should be written before the code ideally, or with the PR at the very least.