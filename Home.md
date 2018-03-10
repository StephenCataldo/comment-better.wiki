Welcome to the comment-better wiki!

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
