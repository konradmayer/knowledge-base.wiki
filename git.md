# Ressources

https://git-scm.com/book/en/v2 \
https://rogerdudler.github.io/git-guide/ \
http://think-like-a-git.net \
https://dev.to/unseenwizzard/learn-git-concepts-not-commands-4gjc \
https://rachelcarmena.github.io/2018/12/12/how-to-teach-git.html

# Commands

### get file from different branch

```
git switch branch-to
git restore --source branch-from -- file.txt
```
### compare file on different branches

```
git diff mybranch master -- myfile.cs
```

### cherry-pick specific commit

```
git cherry-pick <commit>
```
be aware of the consequences: https://stackoverflow.com/a/881014

### stashing

```
git stash
```

add context info:
```
git stash save "context info text here"
```
get stash back again:
```
git stash pop
```
or a specific stash
```
git stash list 
git stash pop stash@{2}
```

### delete commit back to a specific commit
https://stackoverflow.com/a/1338744:
`git reset --hard` WILL DELETE YOUR WORKING DIRECTORY CHANGES. Be sure to stash any local changes you want to keep before running this command
```
git reset --hard <sha1-commit-id>
```

### set new remote url
```
git remote -v
git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
```

### inspect old code in a separate branch
```
git checkout -b branchname somehash
```

### abort a merge
```
git reset --hard
```
