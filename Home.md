The solution for error 403 is in:
https://stackoverflow.com/questions/7438313/pushing-to-git-returning-error-code-403-fatal-http-request-failed

1. edit .git/config file under your repo directory
2. find url=entry under section [remote "origin"]
3. change it from url=https://MichaelDrogalis@github.com/derekerdmann/lunch_call.git to  url=ssh://git@github.com/derekerdmann/lunch_call.git. that is, change all the texts before @ symbol to ssh://git
4. Save config file and quit. now you could use git push origin master to sync your repo on GitHub


### this is title
## this is subtitle
- this is an item list
- another bullet

$\lambda = 2c^2$

# Git Command
dir /d E:\
//cd
//git init
//git status
//git add -A
//git rm (remove)
//git pull
//git clone
