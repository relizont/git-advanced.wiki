# Welcome to the git-advanced wiki!
This tutorial uses Git-flow branching model(strategy).

## Source

[The Computer Revolution Timeline](https://en.wikibooks.org/wiki/The_Computer_Revolution/Timeline)

## Things to know:

- [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/)
- [Git flow (Leanpub)](https://leanpub.com/git-flow/read)
- [Git flow cheatsheet](http://danielkummer.github.io/git-flow-cheatsheet/)
- [A better git log](https://coderwall.com/p/euwpig/a-better-git-log)
- [Chrome Markdown Viewer](https://chrome.google.com/webstore/detail/markdown-viewer/ckkdlimhmcjmikdlpkmbgfkaikojcbjk)

**Pretty git log graphs**
```
 git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
 git lg
 git lg -p
```

## Install git flow

[https://github.com/petervanderdoes/gitflow-avh](https://github.com/petervanderdoes/gitflow-avh)

[https://github.com/petervanderdoes/gitflow-avh/wiki/Installation](https://github.com/petervanderdoes/gitflow-avh/wiki/Installation)

try out the command in the terminal
`git flow version git flow`

## Start a normal git repo initialization
``` 
 mkdir git-advanced
 cd git-advanced
 git init
 touch timeline.md
 git add . && git commit -m "Initial commit" 
 vim timeline.md
 git add . && git commit -m "19th century timeline added"  
```

Push an existing repository from the command line
```
git remote add origin git@github.com:relizont/git-advanced.git
git push -u origin master
```

## Git flow Initialization
```
git flow init
git flow feature start twenty-century
vim timeline.md
git add . && git commit -m "20th century timeline added"
```

Create new feature branch `thirty-century` from `develop` branch
```
git flow feature start thirty-century
vim timeline.md
git add . && git commit -m "30th century timeline added"
```

Finish feature branch `thirty-century`
```
git flow feature finish thirty-century
```

Create new feature branch `forty-century` from `develop` branch
```
git flow feature start forty-century
vim timeline.md
git add . && git commit -m "40th century timeline addded"
git flow feature publish forty-century
git flow feature finish forty-century
```

Getting a published feature `forty-century`
```
git flow feature pull origin forty-century
vim timeline.md
git add . && git commit -m "finish timeline details for forty century"
git push
git flow feature finish forty-century
```

Create release branch from develop using [semantic versioning](http://semver.org/)
```
git flow release start 0.1.0
git flow release publish 0.1.0
git flow release finish 0.1.0
git push origin master
git push origin develop
```

Create hotfix branch from master using [semantic versioning](http://semver.org/)
```
git flow hotfix start 0.1.0
git flow hotfix publish 0.1.0
git flow hotfix finish 0.1.0
git push origin master
git push origin develop
```