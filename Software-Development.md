I decided to write this wiki page, so that we have our general approach to software development documented somewhere to avoid misunderstandings. Please feel free to contribute to the site.

## How to use git

### The problem with only one master branch

I think it is a good idea to use branches. It may not be strictly necessary, but consider the situation where we only have one master branch: Suppose that two people start to work on the code, starting their work based on the same commit. When one of them is done she/he may want to commit and push the code, which would work fine. After that push the other person will also eventually want to commit and push. Now the global master version is of course in a new state. In such a case the second person needs to pull the new master version before they can push. The pull here not only fetches the code from the repo, but also merges the remote changes (pushed by the first person) with the local commit. Now this might be unproblematic in many cases where git can automagically merge the two change sets because there is no overlap between the two. But this is not always the case, for example when two people work on the same function their changes may quite likely interfere. In such a case you would have to resolve those conflicts manually which would require you to read through the code of the other person. Because we are five people problems like that might occur quite often.

### The solution: multiple branches

Now I would like to propose the following solution:

![workflow](http://i.imgur.com/pmdO0T5.png)

As you can see on the poorly drawn chart, we would each have our seperate branch for a week, on which we can implement new features or squash bugs. Everyone only pushes to their branch, so that no interference can happen. You can however still see what others are up to, because all branches are public (you can even checkout branches of other contributors locally and run their code without interference). Now when we come together again to the weekly exercise session, we will be able to discuss together how we can merge all the branches back to the master branch in case there are conflicts. When we have merged everything back we have a new master version from which we can branch again, and so on ..

### A few useful git commands

* `git rm <file>` removes \<file\> from your current branch and stages that change for the next commit
* `git checkout <branch name>` switch to the branch \<branch name\> if it exists already locally
* `git checkout -b <branch name>` create the local branch \<branch name\> and switch to it
* `git pull` fetch the commits of the current branch from the corresponding branch in the global repo
* `git status` show the local changes made on the current branch and the name of the branch
* `git log` show the history of the current branch
* `git push -u origin <branch name>` create the remote branch \<branch name\> and push the current branch into it, make sure that \<branch name\> is the name of the current branch or your remote branch will have a different name than your local.
* `git push origin HEAD` push the changes of the current branch to the corresponding branch in the remote repo, if the current branch doesn't exist remotely this command will terminate with an error message.
* `git merge master` merges the master branch into your current branch.

For the last two commands alternatives exist, but I think these versions here are the safest.
As you will see branches don't add much complexity, you just need to be aware on which branch you are currently