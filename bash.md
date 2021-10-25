# network
### List mountpoints
with type in human readable

```
df  -aTh
```
# ssh
### How to keep processes running after ending ssh session?
From https://askubuntu.com/a/222855

Option 1 - If know ahead:
```
nohup long-running-command &
```
logs stdout to nohup.log

Option 2 - To detach an already running process:

```
ctrl+z
bg
disown -h
```
If you want to "background" already running tasks, then Ctrl+Z then run bg to put your most recent suspended task to background, allowing it to continue running. disown will keep the process running after you log out. The -h flag prevents hangup.

# displays

### mirror screens from commandline

https://askubuntu.com/a/462084

query displays
```
xrandr --query
```
mirror (replace eDP-1 and DP-2 with the actual displays)
```
xrandr --output eDP-1 --same-as DP-2
```

# sysadmin

### find big files
```
ncdu
```