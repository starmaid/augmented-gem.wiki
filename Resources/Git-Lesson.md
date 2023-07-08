# Git Lesson

**Git** is a SCM (source code management) or SVC (source version control) software that allows one or many developers to work together on projects.

**GitHub** is an online file storage system and set of tools for managing git repositories.

## Install
- [install git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [install git lfs](https://git-lfs.com/)

## History
- why do we have VCS?
- you modify a file, i modify a different file. easy!
- what if we modify the same file.
- its effort to host your own git remote: so github was created

## Landmarks

- the .git directory
- README files (and markdown in general)
- .gitignore files

## Use

### Getting set up

### Feature Addition Workflow

- main branch is protected.
- you go to the issues tab. you pick an issue. 
- this issue is a feature request. you say you are working on it. and 
- pull the latest version of the main branch
- create a branch locally for that feature/63-feature-name
- make changes
- add only the files you want to modify
- commit the changes periodically. ideally you commit when you either reach a good stopping point, finish forthe day, or finish the feature.
- push your local changes up. ideally you do this at the end of your coding session, or if you need to showsomeone else your code.
merging back in
- when you have completed a feature and have teated it to satisfaction, it needs to be merged into main
- in the web UI, create a merge request. 
- it is likely the main branch will have changes you do not have in your branch. you will have to merge thesechanges into YOUR branch.
- then, you can merge the now clean changes into the main protected branch.
- assign a reviewer. this person will look over the changes and say its ok. usually takes under a minute andis good to get other eyes on the changes
- merge into main
- if there are conflicts, you will have to resolve them. if the web UI doesnt support it, you can always usevsc to manage locally
- if the merge is really complex, we can have a merge party: a sudden, impromptu meeting where anyone who isavailible comes to backseat merge
- finish the merge. remember to pull main afterward so you get a copy locally.

```
// get the repo onto your system the first time
git clone <url> 

// pull changes from remote
git pull

// list all branches
git branch -la

// make a new branch and track it on remote
git status
git checkout -b <newbranch>
git push --set-upstream origin <newbranch>

// checkout a remote branch locally
git checkout -b localbranchname --track origin/remotebranchname

// reset
git reset --hard HEAD
git fetch origin
git reset --hard origin/<branch>

// revert a single file to the current commit
git restore [path]

//merge
git fetch origin
git checkout 'destination_branch'
git merge --no-ff 'incoming_branch'

// if u wanna go back
git merge --abort

// delete a branch
// move off the branch first
git checkout branchyouwanttokeep
git branch --delete badbranch
```

## Pipelines
- i have set up a pipeline that auto-builds the main branch code on each commit. you can thus downloadplayable EXEs from the pipelines page.
- on tags, a release will also be built. this will appear on the releases page.

## Google Drive
- i have created a parallel structure inside the project
- i am using rsync locally to copy them
- my computer will do this automatically every night.
- if you are working on an asset specifically, you can copy it. just make sure its in the same place with thesame name.
- google drive will be considered the master location. changes on the unity project will be overwritten
