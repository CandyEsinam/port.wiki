*Welcome to the port wiki!

To start working on a new ticket:
- Pull current changes from the default branch
```
git pull
```
- Make sure to start a new branch off the main branch. Your branch's name should be your ticket id.
```
git checkout -b "ticket_id" origin/main
```

**Commit message.

commit messages should start with ticket_id: message
for example:
```
git commit -m "MPW-1: initial commit"
``` 

