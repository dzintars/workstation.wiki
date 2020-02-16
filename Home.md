Welcome to the workstation wiki!

## Compton

Compton is required for i3wm if you want to have fancy transparency and shadows for windows.
Its configuration is located in `~/.config/compton.conf`

To configure Compton `opacity-rule` you need to know application class or class name. Easiest way to find it is to use `xprop` CL tool. Run it and point cursor to application. You will see bunch of output including line neat to the end of output `WM_CLASS(STRING) = "gnome-terminal-server", "Gnome-terminal"`. So you can use those to define custom opacity rules in Compton.

To restart compton you need to kill any running compton process.Search an process id with `top` or kind tool and execute `kill 2216`. This will kill running compton. Then all you need to do is to run `compton` in terminal. When you change some property stop compton in terminal by `ctrl + c` and run it again.

To run Compton as background process use `compton &`.

To run Compton automatically every time you start i3wm add `exec --no-startup-id "compton -b"` to the end of `~/.config/i3/config`.

## Zsh

To run ZSH you need some terminal emulator like Gnome-terminal or URxvt. IIRC URxvt comes with i3wm by default. But Gnome desktop environment includes it's own gnome-terminal. Some people recommend to use ZSH in URxvt. I found somewhat URxvt too complicated to use. As example familiar command like ctrl + shift + c | v does not work out of the box, etc and requires configuration out of the box. So i stick with gnome-terminal for now. I general i want to get rid of Gnome, but later.

Clear text from right to left - `ctrl u`
Clear text from left to right - `ctrl k`

To customize i3wm theme there is a good toll called `lxappearance`.

Breeze icon pack
```sh
sudo dnf install breeze-icon-theme
```

## Theme
https://github.com/adapta-project/adapta-gtk-theme

## Ranger
To open selected file use `:open_with vim`.
To enable text file syntax highlighting use `sudo dnf install highlight` and reopen Ranger.
To show hidden files use `z h`
https://www.digitalocean.com/community/tutorials/installing-and-using-ranger-a-terminal-file-manager-on-a-ubuntu-vps

To open Ranger via i3wm shortcut add `bindsym $mod+Shift+Return exec gnome-terminal -e ranger
` in `~/.config/i3/config`.

## Powerline

If you installed Powerline probably you will notice that some icons are squeezed. This is because of font character width. To solve that you need to configure your terminal emulator to use mono space fonts where all font characters has the same width. The same applies to Polybar. In Gnome-terminal go to Edit -> Preferences. Select your profile and under Text tab tweak your fonts. I am using Monospace Regulear 10.

- Fedora
- Nvidia
- i3wm
- i3lock
- Polybar
- Alacritty
- Powerline
- Pcmanfm
- Ranger
- Zsh
- Tmux
- Feh
- Theme
- Cursor
- Icons
- NeoVim

[Menlo font for Powerline](https://github.com/abertsch/Menlo-for-Powerline)