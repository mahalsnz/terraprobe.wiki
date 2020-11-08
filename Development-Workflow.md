# Welcome to the soilmoisture wiki!

## Workflow

Keep simple for now. Just work on master branch.

(If you need to clone from github)

```bash
cd dev

ls -la
ansible
.git
README.md
soil
```

git status
On branch master
Your branch is up to date with 'origin/master'.nothing to commit, working tree clean

`git remote set-url origin git@github.com:mabbettbyron/soilmoisture.git` (after ssh setup)

```
git remote -v
origin	git@github.com:mabbettbyron/soilmoisture.git (fetch)
origin	git@github.com:mabbettbyron/soilmoisture.git (push)
upstream	https://github.com/mahalsnz/soilmoisture.git (fetch)
upstream	https://github.com/mahalsnz/soilmoisture.git (push)
```

You may have to merge your local with the upstream master branch

`git merge upstream/master`

Add and update files for local staging

`git add .`

Staging Modified Files

`edit README.md`
`git add README.md`

Commit stage files

`git commit -m "#6 - Initial Django setup to display Fruition logo."`

Pull the master branch from your origin (your github account) to make sure changes you have made locally are up to date with what's at github. 

`git pull origin master`

Make sure you merge now and again with the upstream master where others have had work merged into.

`git merge upstream/master`

_remote: Enumerating objects: 1, done._
_remote: Counting objects: 100% (1/1), done._
_remote: Total 1 (delta 0), reused 0 (delta 0), pack-reused 0_
_Unpacking objects: 100% (1/1), done._
_From https://github.com/mahalsnz/soilmoisture_
   _7940f66..5df1f9f  master     -> upstream/master_

`git status`

_On branch master_
_Your branch is ahead of 'origin/master' by 1 commit._
  _(use "git push" to publish your local commits)_

_nothing to commit, working tree clean_

`git push`

```
_Counting objects: 23, done._
_Delta compression using up to 4 threads._
_Compressing objects: 100% (19/19), done._
_Writing objects: 100% (23/23), 9.92 KiB | 1.42 MiB/s, done._
_Total 23 (delta 0), reused 0 (delta 0)_
_To github.com:mabbettbyron/soilmoisture.git_
   _027ac1a..0605e44  master -> master
```

## Pull Request

Create a pull request in your github in your repository.

It will compare mahalsnz master branch to your master branch.

Make a comment and assign pull request to mahalsnz.

mahalsnz user will then merge pull request.

## Detached Head

git reflog

get latest checkin (eg. 5c77598)

git checkout -b temp-branch 5c77598

cit checkout master

git push upstream master