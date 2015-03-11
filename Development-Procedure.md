To coordinate work with all the contributors we have, follow the following procedures when contributing. This discussion assumes a basic working knowledge of git, so checkout [this excellent tutorial](https://www.atlassian.com/git/tutorials/) if you need to get up to speed.

### When you begin working on a feature, create a new branch.

We want to reserve the `master` branch for code that has been reviewed and tested, so do development work on a separate branch. You can still collaborate with other team members, though. Feel free to push your "feature branch" up to GitHub. It won't affect `master` and anyone can grab a copy of your changes to test, review, or even take as a starting point for yet another branch.

Give your branch a descriptive name, perhaps including your name to prevent clashes.

### When your feature is ready, create a pull request.

Eventually, your hard work will pay off and your feature will be ready to integrate into `master`. For this, make a pull request comparing `master` to your feature branch.

The plan is for one team (probably Zach, Steve, and Paul) to coordinate the work, and this means reviewing the code and testing the changes. Code review might include recommending different algorithms, cleaner formatting, better comments, etc. The point isn't to waste people's time arguing about tabs vs. spaces (but, come on... spaces!), but to share knowledge about good practices and improve the quality of the code we deliver.

Also, don't worry if GitHub complains that it can't be merged automatically. That just means that someone else's change clashes with yours, i.e., two people try to change line 16 of such-and-such file in different ways. This may require the reviewer to make a manual merge and that might necessitate some discussion. This probably won't happen too often, though.

### What do do when things break.

- First, check the logs. `/var/log/apache2/*`. If you need to ask anyone for help with an issue, finding a relevant line in a log file is really useful!

- If it sounds like a database problem, you might need to run the database migrations. For example, if one group determines a DB column needed to be renamed, the DB in your version of the dev environment won't see the change until the migrations are run. When you pull in the latest changes and see that a file has been added in `database/migrations/`, go ahead and run them.

- If all else fails, log out of the VM, `vagrant halt`, `vagrant destroy`, delete your local repo, and start over. Be careful you don't have unpushed commits that you want to keep. But other than that, this is the "reboot" option. Don't hesitate to use it if you've really hosed your environment.

### Don't rewrite history, unless no one will know.

If you're shaky with git, ignore this section.

One thing you can do with git is called "rebasing", which essentially rewrites history. This can be  good, but it can also be bad.

Here's why it's good. When you develop with version control, it's a *very good idea* to commit frequently. Every sub-task you complete, commit! Then, if you mess up on the next task, you can just roll back to the last commit. Nice and easy.

But when your feature branch gets merged, it floods the project's commit history with a lot tiny changes. Ideally, your feature's revisions would just show up as one big commit. You can use rebasing to make that happen, but you should only do it before you push the branch out into the world.

Now the bad part. If you rebase after the old record of history has been pushed up to GitHub, someone might have grabbed it. Then when you push the new record of history, the two will clash and it can be a pain to fix.

So, if you want to keep your pull requests tidy, learn how to rebase. But do it before you push things up to GitHub. You could even do it right before your feature branch is about to get merged into `master`, but realize it may cause issues with people who are using your branch but might have the old history. 

Just never, ever, ever rebase `master`. Not worth the trouble.