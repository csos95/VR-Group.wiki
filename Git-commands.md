Basic git commands

Each time you install git to a new computer you **must** configure the username and email.

| command | action | example |
| ------- | ------ | ------- |
|git config --global user.name "[username]"|set the username git will commit with|git config --global user.name "csos95"|
|git config --global user.email "[email]"|set the email git will commit with|git confit --global user.email "test@example.com"|
|git clone [repository url]| clone a repository | git clone https://github.com/csos95/VR-Group.git|
|git status| check the current status of the repository||
|git add [file]|stage a file|git add newfile.txt|
|git commit -m "[message]"|commit staged files with a given message|git commit -m "added newfile.txt"|
|git push [remote] [branch]|push changes|git push origin master|
|git pull [remote] [branch]|pull changes|git pull origin master|