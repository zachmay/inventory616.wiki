To coordinate work with all the contributors we have, follow the following procedures when contributing. This discussion assumes a basic working knowledge of git, so checkout [this excellent tutorial](https://www.atlassian.com/git/tutorials/) if you need to get up to speed.

**When you begin working on a feature, create a new branch with a descriptive name.**

We want to reserve the `master` branch for code that has been reviewed and tested, so do development work on a separate branch. You can still collaborate with other team members, though. Feel free to push your "feature branch" up to GitHub. It won't affect `master` and anyone can grab a copy of your changes to test, review, or even take as a starting point for yet another branch.

**When your feature is ready, create a pull request.**

Eventually, your hard work will pay off and your feature will be ready to integrate into `master`. For this, make a pull request comparing `master` to your feature branch.

The plan is for one team (probably Zach, Steve, and Paul) to coordinate the work, and this means reviewing the code and testing the changes. Code review might include recommending different algorithms, cleaner formatting, better comments, etc. The point isn't to waste people's time arguing about tabs vs. spaces (but, come on... spaces!), but to share knowledge about good practices and improve the quality of the code we deliver.

Also, don't worry if GitHub complains that it can't be merged automatically. That just means that someone else's change clashes with yours, i.e., two people try to change line 16 of such-and-such file in different ways. This may require the reviewer to make a manual merge and that might necessitate some discussion. This probably won't happen too often, though.