Easier way to clean up the local branches when a remote branch is merged. Make the life easy..

Steps:
1. Add this to your Git configuration by running `git config -e --global` in terminal
2. Add the following command at the end of the file on insert mode

`[alias]
cleanup = "!git branch --merged | grep  -v '\\*\\|master\\|develop' | xargs -n 1 git branch -d"`

3. Save using :wq command.
4. In terminal run git cleanup