# intercom

A tab bar and a window menu for tmux, made for fingers: one session on the computer, the same one from the
tablet and the phone.

```
  ▁▁▁
  ━━━     0 │ shell     1 │ ✻ website bakery    X                                      ╺╋╸
  ▔▔▔
```

- **Tab bar** three rows high. `☰` opens the window menu, a tap on a tab goes there, `╺╋╸` opens a window.
  The red `X` asks `close?`; a second tap within 4 seconds closes the window.
- **On a narrow screen**, when the tabs don't fit, the bar shows the current window: a tap on it opens the menu.
- **Window menu** over the terminal: open, close, add windows, with the folder and program of each.
  It opens with `☰` or `ctrl-space`, and closes with the same: `☰` turns into `×`. A tap outside closes it too.
  In touch mode, or under 80 columns, it takes all the page, above the bar.
- **Touch and keyboard**: phones and tablets get rows three lines high, swipe to scroll and big buttons;
  the others get one-line rows. The keys work everywhere.
- **Claude Code**: windows running it start with `✻`.
- **Themes** change the colours and the layout of the bar. Each one is a small file: put yours in a folder and the menu
  lists it.
- One Python file, standard library only, and a tmux config.

Needs tmux 3.4 or later and Python 3 (on macOS: `xcode-select --install`). Built and used on macOS;
Linux should work but is untested.

## Install

```sh
brew install stosumarte/tap/intercom
```

then add to `~/.tmux.conf` the `source-file` line brew prints. Without Homebrew, clone this repository and add

```tmux
source-file ~/src/intercom/tmux.conf
```

with the real path of the clone: the script is looked for beside that file. Then `tmux source-file ~/.tmux.conf`.
It sets the status bar, the mouse, the window names and `window-size latest`; everything else in your config stays yours.

## From the phone and the tablet

Any SSH or mosh app works. To land in the shared session, `main`, at login, put this at the very top of the `~/.zshrc`
(or `~/.bashrc`) of the computer:

```sh
[[ -n $SSH_CONNECTION && -z $TMUX && -t 0 ]] && exec intercom attach
```

The windows fit the device used last. iPhones, iPads and Androids that connect over Tailscale get touch mode by
themselves. For any other device, or to change your mind, open the menu from the device, press `c` (settings) and open
`DEVICES`: Enter or a tap on its row changes the mode, and the choice goes in the config.

With a clone, write the path of the script instead of `intercom`.

## iTerm2 on the Mac

Set the profile's command to `intercom attach`, with its full path. **Use iTerm native tabs?** is a question of the
menu's settings, `iterm_tabs` in the config:

- **yes** (default): the windows are iTerm's own tabs. All the devices are in sync: changing window on one changes it
  on the others.
- **no**: the Mac has the tab bar too, and each device stays on its own window. The windows are the same for all: one
  opened or closed on a device appears or goes on the others.

A change counts from the next connection.

## Keys

`ctrl-space` opens the menu and closes it; `key` in the config changes it. It works without tmux's prefix, so the
programs in tmux don't get that key any more. If it is your prefix, or macOS or iPadOS keeps it to change the input
language, choose another one, as `M-w` or `F5`. With a keyboard the menu starts on the window you used before, so
`ctrl-space` `enter` goes back and forth between two windows. In the menu:

| key | does |
| --- | --- |
| `↑` `↓` or `k` `j`, `home` `end`, `enter` | move, open |
| `/` | search by window, folder or program; `esc` goes back to the whole list |
| `0`-`9` | go to that window |
| `n` | new window |
| `x` | close the window, or remove the device, after a question |
| `c` | settings: theme, animation, iTerm native tabs and devices |
| `e` | in the settings: the config in your editor; what you save takes effect when you close it |
| `esc` `q` | back, exit |
| `prefix` `c`, `n`, `p`, `&` | as in tmux: new window, next, previous, close |

## Config

`~/.config/intercom/config.ini`, optional. These are the defaults:

```ini
[intercom]
# the name of a theme: the menu's settings list them, with yours (see Themes)
theme = claude
# xterm-256 colour of the active tab and the highlight; empty = the theme's
accent =
# en, it, or auto (from $LANG)
language = auto
# the intercom in the menu: 3d (turning), static, braille, braille_static or off
animation = 3d
# the key that opens and closes the menu, by itself: C-Space, M-w, F5...; empty = none
key = C-Space
# on the Mac: yes = iTerm native tabs, all the devices in sync; no = the tab bar, each device on its own window
iterm_tabs = yes
# the editor for this file in a terminal: from a phone or a tablet, or without a desktop one. Empty = the menu asks
terminal_editor =
# with Arturo: tab names of 1 to 3 words, written by Claude Haiku (uses your Claude plan)
labels = no

[devices]
# only for what Tailscale can't tell: name = address (the first field of SSH_CONNECTION), touch or keyboard
# tablet = 192.168.1.20, touch
```

The menu's settings open it with `e`. On the computer that is the desktop editor, if you set one as tmux's `editor`
option: `set -s editor "code --wait"` in `~/.tmux.conf`. From a phone or a tablet, or without a desktop one, it is
`terminal_editor`: the menu asks which one the first time it opens, among those installed (nano, vim, nvim, micro,
hx, emacs).

If you change the config elsewhere, `tmux source-file ~/.tmux.conf`. `intercom --check` prints what it reads.

## Themes

`THEME` in the menu's settings lists them: the menu wears each one as you move, Enter or a tap keeps it. They are claude,
ember, ocean, forest, violet, mono, and dusk, with tabs of two lines, the window, then its number and folder, over a
checkerboard:

```

   ≡   ▄ website ▀▄  bakery    ×  ▄ notes ▀▄▀▄▀▄▀▄▀▄▀▄   ╺╋╸
       ▄ 0 site ▀▄▀  1 bakery     ▄ 2 notes ▀▄▀▄▀▄▀▄▀▄
```

To install a theme, put its file in `~/.config/intercom/themes/`: the menu lists it with the others. To make one, copy
[themes/dusk.ini](themes/dusk.ini) there and edit it. A file with the name of a theme of intercom takes its place.

```ini
[colors]
# xterm-256 numbers: accent, dim, green, red, line
accent = 135
# only for the folders layout: tab, tab_texture, back, back_texture, button, close, number
tab = 55

[bar]
# blocks: the bar above; folders: tabs of two lines, the window and its folder
layout = folders
# folders: the checkerboard, yes or no
texture = yes
```

Everything is optional. A file holds only colours and these options, never tmux code, so a theme from someone else
can't run anything. `intercom --check` lists the lines it doesn't understand.

## With lobby

[lobby](https://github.com/stosumarte/lobby) is a launcher for new terminal tabs. The two are independent, each
with its own config file.

To open every new window on lobby, `set -g default-command "lobby --auto"` in `~/.tmux.conf`.

## With Arturo

With the Arturo plugin for Claude Code, a tab takes the title Arturo gives the session, and in iTerm2 it turns
orange while the session waits for you. Without it, Claude Code's own title stays, after the `✻`.

## Working on it

- Never `switch-client` from a hook: iTerm reads it as a session change and closes its tabs.
- With iTerm native tabs, never one grouped session per device: iTerm sends `select-window` without a session, and
  a click on the Mac moves the tablet.
- Whatever `run-shell` starts must exit 0, or the error shows up on another device's screen.

To release, bump `__version__` in `intercom` and push to main: CI runs `intercom --check`, publishes the release
and updates the Homebrew formula.

## License

GNU GPL v3 ([LICENSE](LICENSE)).
