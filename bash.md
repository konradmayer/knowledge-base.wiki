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
