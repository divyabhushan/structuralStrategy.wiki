# 1. Step 1: Create the initial project structure
`mkdir structuralStrategy
cat<<eom>>README
#version:1.0
#author:Divya
eom

mkdir code
vi code/code.sh

git add . & git commit -m "Initial project structure" 

#Tag the initial commit
git tag -a v1.0 -m"v1.0 Product release."

#Rename “master” to “master_prod”
git branch -mv master master_prod
`
# 2. Step 2: Create branches
`git checkout -b prod

git checkout -b release
git tag -a r1.0 -m"r1.0: release."

git branch dev
git branch hotfix
git branch uat

git checkout dev

git branch feature
`
