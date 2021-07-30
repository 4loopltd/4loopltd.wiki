# Git Cheatsheet

## clone

### usr:pwd
`git clone https://username:password@github.com/username/repository.git`


### without pwd
`git clone https://username@github.com/username/repository.git`


### Using multiple accounts
[windows](https://medium.com/@pinglinh/how-to-have-2-github-accounts-on-one-machine-windows-69b5b4c5b14e)
[linux](https://stackoverflow.com/questions/10054318/how-do-i-provide-a-username-and-password-when-running-git-clone-gitremote-git)


### ssh config
`~/.ssh/config`

Use the `~/.ssh/config` file as suggested in other answers in order to specify the location of your private key, e.g.
```
Host github.com
  User git
  Hostname github.com
```

## create and checkout
`git checkout -b {new-branch}`

### To remove a local branch from your machine:
`git branch -d {the_local_branch}` use -D instead to force deleting the branch without checking merged status

### To remove a remote branch from the server:
`git push origin --delete {the_remote_branch}`

### list branches
`git branch`
`git branch --all`

### create a new repository on the command line
```
echo "# notes" >> README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin https://github.com/4loopltd/notes.git
git push -u origin master
```

### or push an existing repository from the command line
```
git remote add origin https://github.com/4loopltd/notes.git
git push -u origin master
```

## squash
```
git log
git rebase -i HEAD~4
git push origin master --force
```

## Revert

### Last committed state
`git reset --hard`

### Revert the last commit
`git revert HEAD`

### Revert specific commit
`git revert {ID}`

### Fix the last commit
`git commit -a -amend`