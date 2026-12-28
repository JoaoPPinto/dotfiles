# dotfiles

Personal dotfiles, managed with yadm. Designed around Fedora and CachyOS.

## Dependencies
 
### Required
 
| Tool | Why | Fedora | Arch / CachyOS |
|---|---|---|---|
| zsh | The shell | `zsh` | `zsh` |
| git | Cloning, and fetching the plugin submodules | `git` | `git` |
| less | `PAGER` | `less` | `less` |
| neovim | `EDITOR`, and the `vim` alias | `neovim` | `neovim` |
 
### Optional
 
The config degrades gracefully without these.
 
| Tool | Why | Fedora | Arch / CachyOS |
|---|---|---|---|
| bat | `cat` alias (only set if `bat` is installed) | `bat` | `bat` |
| foot | `TERMINAL` is set to it | `foot` | `foot` |
| ripgrep | Not aliased, but the intended `grep` replacement | `ripgrep` | `ripgrep` |
| fd | Not aliased, but the intended `find` replacement | `fd-find` | `fd` |
| fastfetch | System summary, to check a new setup | `fastfetch` | `fastfetch` |

### Desktop

| Tool | Why | Fedora | Arch / CachyOS |
|---|---|---|---|
| sway | Compositor | `sway` | `sway` `swaybg` `xorg-xwayland` |
| start-sway | Session script, loads `sway/environment` | `sway-config-fedora` | copied from this repo |
| sway-systemd | Session targets, cgroups, XDG autostart | `sway-systemd` | `sway-systemd` (AUR) |
| waybar, rofi, mako | Bar, launcher, notifications | same names | same names |
| lxqt-policykit | Graphical admin password prompts | pulled in by `sway-config-fedora` | `lxqt-policykit` |
| swayidle, swaylock | Idle and lock | same names | same names |
| brightnessctl, playerctl, pavucontrol | Brightness, media and volume | same names | same names |
| pactl | Volume keys | `pulseaudio-utils` | `libpulse` |
| grimshot | Screenshots | `grimshot` | `sway-contrib` |
| notify-send, wl-copy | Notifications, clipboard | `libnotify` `wl-clipboard` | `libnotify` `wl-clipboard` |
| kanshi | Monitor layouts, `laptop` class only | `kanshi` | `kanshi` |
| SauceCodePro Nerd Font | Terminal font | downloaded from Nerd Fonts | `ttf-sourcecodepro-nerd` |
| Roboto, Font Awesome | Waybar text and icons | `google-roboto-fonts` `fontawesome-6-free-fonts` | `ttf-roboto` `otf-font-awesome` |

Optional: the Gruvbox-Plus-Dark icon theme, used by rofi.

## Setup on a new machine
 
First install `git` and `yadm`.

**Arch / CachyOS:** plain Arch also needs [`paru`](https://github.com/Morganamilo/paru)
(CachyOS has it in its repos).

```sh
sudo pacman -S git yadm
```

**Fedora:** `yadm` is not in the repos, so install the released script. `dnf` won't update
it; to upgrade, repeat this with a newer version and its checksum.

```sh
sudo dnf install git
curl -fsSL -o /tmp/yadm https://raw.githubusercontent.com/yadm-dev/yadm/3.5.0/yadm
echo "d8c2d661725b98e9910e4a59b58beed5cfb01f5196a825a08668ff0887f7441d  /tmp/yadm" | sha256sum -c \
  && sudo install -m755 /tmp/yadm /usr/local/bin/yadm
```

Then clone without running the bootstrap yet:

```sh
yadm clone --no-bootstrap https://github.com/JoaoPPinto/dotfiles.git
```

Set the classes that apply to the machine, if any:

| Class | For | What it does |
|---|---|---|
| `laptop` | Laptops | Installs and starts kanshi, for switching monitor layouts |
| `desktop` | The desktop PC | Fixed two-monitor layout, waybar on `DP-3` |
| `nvidia` | Proprietary Nvidia driver | Nvidia graphics settings |

```sh
yadm config --add local.class laptop   # repeat for each class
yadm alt
```

Then run the bootstrap:

```sh
yadm bootstrap
```

It installs everything above except the optional icon theme. On Fedora it also removes
`dunst`, which the Sway spin installs, so that mako handles notifications.

At login, choose the session that runs `start-sway` ("Sway (Start Script)" on Arch).

### Check that it worked

Log in to the Sway session, then run:

```sh
yadm status                                  # clean
fastfetch                                    # WM: Sway, Shell: zsh, Terminal: foot, font SauceCodePro at 10pt
systemctl --user is-active waybar swayidle   # both "active"
swaymsg -t get_outputs | grep -i output      # laptop display should be eDP-1, as waybar expects
notify-send test                             # notification in mako's style
pkexec true                                  # graphical password prompt
```

## Machine-specific shell settings

Put exports, `PATH` entries and completions that only one machine needs in
`~/.config/zsh/.zshrc.local`. `.zshrc` loads it if it exists, and git ignores it. For example:

```sh
. "$HOME/.cargo/env"            # rust
source <(kubectl completion zsh) # kubectl
```

## Updating plugins
 
Submodules are pinned to a specific commit. To update:
 
```sh
yadm submodule update --remote --merge
yadm add .config/zsh/plugins
yadm commit -m "Update zsh plugins"
```

