Welcome to the comment-better wiki!

## Super basic walk-through


git commands
============
Set up git (a program), and an account at Github. Instructions: https://help.github.com/articles/set-up-git/
 
These are the commands Stephen uses \
`mkdir code` \
   This creates a directory called code.  \
`cd code` \
   `pwd` shows you what directory you are in 
[on github, Clone or Download] \
`git clone git@github.com:StephenCataldo/comment-better.git` \

Now switch to the README for the npm commands to set up your working environment!

And when you're ready to do work, create a branch:
`git checkout -b branchname` \

`git add {files you've worked on}`
`git commit -m "{Git Issue Number} nice clear explanation of what you did"`
{repeat above steps till done, and tested!!}

** Switch in your chrome browser

npm commands are on the main README

To run it while you work, pointing chrome at dev:
npm run dev

To create a build,
npm run build

AFTER you've tested that the build works, push to a branch:

git push origin branchname

Other people can then merge your code.


Notes on branches and commits: If your issue are separate, keep the branches separate.
If you're doing work that no one is available to review
and merge, and fur



## Git 
### Branching, super-quick guide (somewhere else will be basic git commands)
Get the up-to-date code (clone it), then checkout a new branch name, like:
git checkout -b 8-images-as-card-labels
work, add and commit as usual. Then push it here so that others can look at it. And when ready, one person can merge it back into master. Beginner tip: checkout a new branch and work on it without merging back, and you're pretty safe from messing up other people's work.
git push origin 8-images-as-card-labels

#### Simple Example Creating a Branch (without the details) (improve, or find better!!!) 
(complex merges are rare ... we're not writing help docs for those, get someone who's done them)

Create an issue. I found a bug, so https://github.com/StephenCataldo/comment-better/issues/13 .   You don't need to know anything else but what is broken to create an issue!
{Set up your basic environment as described in the README. A big one-time step; typically done with help.}
`git checkout master`
`git pull origin master`
   Bring yourself up to date
`git checkout -b 13-bug-in-main-build`
   Start with the issue number.

   Do the work.
`git status`
  See your work
`git add {your work}`
`git commit -m "13 - a message about your work"`
`git push origin 13-bug-in-main-build`
- This pushes your code to the main branch where others can download it and work on it.
- When the branch is ready, go to github and "Create Pull Request"
- Someone who's not a beginner should then "Merge Pull Request" and after testing delete it maybe.

Get ready for the next round of work (these are the first steps above):
`git checkout master`
`git pull origin master`
