### Reusing dotfiles across machines

For Linux and Mac users dotfiles are files like
* .zshrc
* .vimrc

Once you have set these up , you would like to reuse them across many computers
or when you changes systems.

Setup you dotfiles in a folder like

```
~/dotfiles/.vimrc
```

Setup git using ```git init``` and push to a remote repository like **github**,
**bitbucket** etc.
Now changes to these files can be pushed to github and synched across systems.

Finally these files needs to there in certain path for them to work in your
systems.

Create a symbolic link to these files

Example:

```
ln -s ~/dotfiles/.vimrc ~/.vimrc

```

Profit!!

### Chaining Commands

Use ;
```
gss ; gaa ; gcmsg "Test" ; git pull ; git push
```
