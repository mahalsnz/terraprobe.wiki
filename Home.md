# Welcome to the soilmoisture wiki!

## Workflow

Keep simple for now. Just work on master branch.

`cd dev`

`ls -la`
_ansible_
_.git_
_README.md_
_soil_
git status
On branch master
Your branch is up to date with 'origin/master'.nothing to commit, working tree clean

`git remote set-url origin git@github.com:mabbettbyron/soilmoisture.git` (after ssh setup)

git remote -v
origin	git@github.com:mabbettbyron/soilmoisture.git (fetch)
origin	git@github.com:mabbettbyron/soilmoisture.git (push)
upstream	https://github.com/mahalsnz/soilmoisture.git (fetch)
upstream	https://github.com/mahalsnz/soilmoisture.git (push)

Add and update files for local staging

`git add .`

Staging Modified Files

`edit README.md`
`git add README.md`

Commit stage files

`git commit -m "#6 - Initial Django setup to display Fruition logo."`

Fetch upstream to make sure your origin is the same

`git fetch upstream`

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

`git push` (will be asked for password of ssh key until its added)

_Counting objects: 23, done._
_Delta compression using up to 4 threads._
_Compressing objects: 100% (19/19), done._
_Writing objects: 100% (23/23), 9.92 KiB | 1.42 MiB/s, done._
_Total 23 (delta 0), reused 0 (delta 0)_
_To github.com:mabbettbyron/soilmoisture.git_
   _027ac1a..0605e44  master -> master

create pull request in your github. It will be mahalsnz master branch to your master branch for now. Assign to mahalsnz

mahalsnz user will then merge pull request.

Dev Build

Pre-req
Pip installed for python
Ansible installed with boto3

1. Login to malah AWS accout as the username given to you
1. Create a key pair using AWS your own that you have already generated.
1. Set it up properly with right permissions

Clone project from github

1. mkdir dev, cd dev
1. git clone https://github.com/mahalsnz/soilmoisture
1. cd ansible
1. Edit provisioning script and change the keypair variable to your keypairs name
vars
    instance_type: t2.micro
    security_group: launch-wizard-1
    image: ami-0fb7513bcdc525c3b
    _keypair: fruition_
    region: ap-southeast-2
    count: 1
1. ansible-playbook -i hosts -vv aws_provisioning.yml --ask-vault-pass aws_keys.yml
1. Enter password