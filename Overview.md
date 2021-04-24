# An overview over which programs and tools I use

System requirements
* Linux
* [Sway](https://github.com/swaywm/sway) - compositor, desktop environment
* [Waybar](https://github.com/Alexays/Waybar) - status bar for Sway
* [Fish shell](https://github.com/fish-shell/fish-shell) - user friendly command line shell
* [Mako](https://github.com/emersion/mako) - notification manager for Wayland
* [Rofi](https://github.com/davatorium/rofi) - popup menu for launching applications, used in a few scripts
* [wl-clipboard](https://github.com/bugaevc/wl-clipboard) - clipboard manager for Wayland

## Programs I use daily
* [Neovim](https://github.com/neovim/neovim) (nvim) - terminal editor
* [Ripgrep](https://github.com/BurntSushi/ripgrep) (rg) - fast alternative to `grep`
* [fd](https://github.com/sharkdp/fd) - fast alternative to `find`
* [exa](https://github.com/ogham/exa) - modern replacement for `ls`
* [fzf](https://github.com/junegunn/fzf) - fuzzy finder, used in the shell and `neovim`
* [imv](https://github.com/eXeC64/imv) - image viewer
* [mpv](https://github.com/search?q=mpv) - video player
* [yay](https://github.com/Jguer/yay) - AUR helper and pacman wrapper
* [bottom](https://github.com/clementtsang/bottom) - process/system monitor, alternative to `htop`
* [sd](https://github.com/chmln/sd) - an intuitive find & replace CLI, alternative to `sed`

Sway specific tools
* [wf-recorder](https://github.com/ammen99/wf-recorder) - records the screen
* [slurp](https://github.com/emersion/slurp) - select regions in Sway
* [grim](https://github.com/emersion/grim) - take screenshots of the desktop, often used with slurp
* [swayidle](https://github.com/swaywm/swayidle) - idle management daemon, turns off the screen after a time of inactivity
* [swaylock](https://github.com/swaywm/swaylock) - screen locking utility

GUI applications
* [Alacritty](https://github.com/alacritty/alacritty) (terminal)
* [Firefox](https://www.mozilla.org/nb-NO/firefox/new/) - web browser
* [Thunderbird](https://www.thunderbird.net/en-GB/) - email client
* [Spotify](https://www.spotify.com/no/) - music client

Work related tools
* git
* [rbenv](https://github.com/rbenv/rbenv) - version manager for Ruby
* [delta](https://github.com/dandavison/delta) - a viewer for git and diff output
* [docker](https://www.docker.com/) - run apps in containers

## Scripts
Scripts I've made are written in Fish and are located in `.local/bin`. The folder is added to $PATH, making it accessible system wide.

* `all_cpu_temp` - Prints the CPU temperature of all cores
* `avg_cpu_temp` - The average CPU temperature
* `emoji` - Shows a list of all emojis using Rofi. Allows you to search and copy emoji to the clipboards
* `lock_and_suspend` - Locks the screen and suspends the sesions
* `record` - wrapper for wf-recorder, select which part of the screen to record
* `record-rofi` - calls `record` through `rofi`
* `restart-udiskie` - restart udiskie
* `screengrab` - select an area on the desktop and take a screenshot
* `screenshot` - take a screenshot of the whole desktop
* `windowgrab` - select a window and take a screenshot