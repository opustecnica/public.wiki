## USE GIT ON LOCAL REPOSITORY

#### Pre-Requisites
1. Make sure the git executables are in your PATH environment (__e.g. H:\PortableGit-2.23.0-64-bit\bin__)

#### Build
1. Create an empty repository on either a remote drive or remote server (```git init```)
2. Initialize the repository (```git add -A && git commit -am "initial commit"```)
3. Silence on receive operations (```git config receive.denyCurrentBranch ignore```)
4. Set up a post-receive hook
```POSH
'#!/bin/bash' | Add-Content -Path .\.git\hooks\post-receive -Encoding utf8
'echo "Executing post-receive hook..."' |  Add-Content -Path .\.git\hooks\post-receive -Encoding utf8
'echo "Local Path: `pwd`"' |  Add-Content -Path .\.git\hooks\post-receive -Encoding utf8
'git --git-dir=. --work-tree=.. checkout -f' |  Add-Content -Path .\.git\hooks\post-receive -Encoding utf8
# Verify Content
Get-Content -Path .\.git\hooks\post-receive
# Make executable if on Linux - chmod 755  .\.git\hooks\post-receive
```
5. On a different computer, create a clone of the repository 
    1. If the remote repository is accessible via mapped drive: ```git clone file://H:\GIT-TEST\repo-three```
    2. If the remote repository is accessible via ssh: ```git clone user@server:H:/GIT-TEST/repo-three``` (it is convenient to use keys and ssh-agent)
    3. If in a Terminal Session: ```git clone "//teclient/H/GIT-TEST/repo-three```
6. If updating content on the master, there is no need to push/pull.
7. If updating content on the client, proceede normally with ```git add -A && git commit -am "my commit" && git push```

#### BUNDLE and UNBUNDLE
```
cd repo-three
git bundle create H:\Temp\repo-three.git --all -v
#
git clone H:\Temp\repo-three.git H:\Temp\repo-three
# or if already in the new location
git clone H:\Temp\repo-three.git .
```

#### NOTES
It is possible to create a BARE repository (no copy of the code) as a MASTER and have all of the client be a NON-BARE node.
In this case, initiate the MASTER repository with ```git init --bare```.  No need for other configurations.

---

## Check authentication method
```
git remote -v
# if https present, switch to ssh
git remote set-url origin git@github.com:{USERNAME}/{PROJECTNAME}.git
```
## Set alternate ssh client
```
git config --global core.sshCommand 'path to executable'
# escape "\" if on windows
# also set GIT_SSH environmental variable
[Environment]::SetEnvironmentVariable("GIT_SSH", "$((Get-Command ssh).Source)", [System.EnvironmentVariableTarget]::User)
```
## Set global username/email
```
git config --global user.email "user@gmail.tld"
git config --global user.name "user"
```
# Set Editor
```
git config --global core.editor 'path to editor'
```
* https://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration
