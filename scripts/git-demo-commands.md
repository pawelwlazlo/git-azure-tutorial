# Git demo commands

## Setup

```bash
git config --global user.name "Paweł Wlazło"
git config --global user.email "twoj-mail@example.com"
git config --global init.defaultBranch main
git config --global core.autocrlf true
git config --global diff.tool meld
git config --global merge.tool meld
git config --global mergetool.prompt false
```

## Basics

```bash
git init
git status
git add .
git commit -m "Initialize Spring Boot project"
git log --oneline --graph --decorate
```

## Branches

```bash
git switch -c feature/customers-endpoint
git branch
git status
git add .
git commit -m "Add customers endpoint"
git push -u origin feature/customers-endpoint
```

## Sync with main

```bash
git switch main
git pull
git switch feature/customers-endpoint
git merge main
```

## Rebase

```bash
git switch feature/customers-endpoint
git fetch origin
git rebase origin/main
```

## Conflict resolution

```bash
git status
git mergetool
git add .
git commit
```

## Pull request prep

```bash
git log --oneline --graph --decorate --all
git diff main...feature/customers-endpoint
```
