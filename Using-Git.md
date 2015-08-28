Git is a mysterious beast that I'm still figuring out. Here's some info that I figured out for working with the Project 1401 repo. 

FIRST: Git makes a lot more sense if you think about it as a magic file system plus data structures for managing snapshots of changes. This is exactly the sort of think that experienced programmers do well at. If you're NOT an experienced programmer, it will be weird and confusing because the command structure doesn't make sense. Take heart! This [article](http://blog.osteele.com/posts/2008/05/my-git-workflow/) helped me figure out how it works, particularly the _Git Data Transport Commands_ diagram.

Some basic stuff you'll need to do with the 1401 repo after your initial clone:

**Apply the Latest Version to your own repo** - When you cloned 1401, Git set it as an "upstream" repo. You will need to do the following, assuming you're doing development in a branch called 'mybranch'.

* First, just to be safe, copy your entire project folder somewhere as a backup. Copy the folder for the entire project, so the all-important `.git` directory is preserved. 
* `git fetch upstream` - grabs the changes from the project 1401 repo into your local repo, but doesn't actually touch your files in the working directory. This grabs all branches, including the 'master' branch
* `git checkout mybranch` - switch your working directory to your local 'mybranch'. If you have uncommitted changes you might want to `git stash`
* `git merge upstream/master` - this merges the project 1401 files into your 'mybranch' branch. You'll have to resolve any conflicts and when you're done commit them back to your local repo.

This should not erase any of your changes or additional files, though if you've modified any of the project-1401 files you may have to deal with that. You can easily extend the key 1401 objects and add onto to them.