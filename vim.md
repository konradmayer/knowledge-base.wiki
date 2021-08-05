## search from text in buffer
from https://medium.com/usevim/vim-101-pasting-into-command-line-mode-db5946a1e8a7#:~:text=For%20example%2C%20let's%20say%20you,escape%2C%20and%20then%20%2F%20to%20search

- In Normal mode, type "ayw to yank a word
- Press escape, and then / to search
- Then press CTRL-R and a to put register a

## jumplist
from https://vim.fandom.com/wiki/Jumping_to_previously_visited_locations

- Press Ctrl-O to jump back to the previous (older) location.
- Press Ctrl-I (same as Tab) to jump forward to the next (newer) location.

Display the jump list for the current window with:
```
:jumps
```
great in combination with `gf` (go to file) and `gd` (go to definition)