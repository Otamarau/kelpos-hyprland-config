# Kelpos Hyprland Config

Personal Hyprland configuration for a dual-monitor desktop, using the Hyprland 0.57+ Lua API.

## Included

- `hyprland.lua`: active configuration, monitor layout, keybindings, startup applications and window rules.
- Rofi outside-click dismissal and a subtle 20% dim behind the menu.
- `hyprpaper.conf`: wallpaper setup.
- Hyprlock configuration and media/Cava helper scripts.
- `bin/rofi-toggle.sh`: launcher used by Super + Space.
- `bin/kelp-wallpaper`: muted, looping video wallpaper on all displays, with a Hyprpaper fallback.
- `hyprland.conf`, `monitors.conf` and `workspaces.conf`: legacy configuration retained for reference. The Lua configuration is active.

## Setup

Back up your existing configuration before copying files. Adjust monitor names, positions, refresh rates, wallpaper paths and startup applications for your machine.

```sh
mkdir -p ~/.config/hypr ~/.local/bin
cp hyprland.lua hyprpaper.conf hyprlock.conf hyprlock-cava.conf ~/.config/hypr/
cp -r Scripts ~/.config/hypr/
install -m 755 bin/rofi-toggle.sh ~/.local/bin/rofi-toggle.sh
install -m 755 bin/kelp-wallpaper ~/.local/bin/kelp-wallpaper
hyprctl reload
```

Wallpaper and profile images referenced by the configurations are local assets and are not included.

## Kelp video wallpaper

The launcher plays `~/Videos/Wallpapers/kelp-forest.webm` using mpvpaper. Audio is disabled, playback loops, hardware decoding is requested, and the picture fills each display (cropping as needed). If mpvpaper or the video is missing, or playback exits, it falls back to Hyprpaper. Configure a valid static image in your own `hyprpaper.conf`.

Install mpvpaper from the AUR on Arch, then start the wallpaper:

```sh
yay -S --needed mpvpaper
nohup ~/.local/bin/kelp-wallpaper start >/dev/null 2>&1 &
```

The included Hyprland configurations launch it at login. To return to the static wallpaper, including on future logins:

```sh
~/.local/bin/kelp-wallpaper static
```

Run `start` again to re-enable the video. Static mode is also useful for saving laptop battery. Playback diagnostics are written to `~/.local/state/kelp-wallpaper/player.log`.

### Set up another Hyprland machine

Install `mpvpaper` and `hyprpaper`, then copy just the launcher; the desktop monitor layout is not needed on a laptop:

```sh
mkdir -p ~/.local/bin ~/Videos/Wallpapers
install -m 755 bin/kelp-wallpaper ~/.local/bin/kelp-wallpaper
```

The video is stored separately in the NAS share's `wallpapers` folder. With that share mounted at `/mnt/nas`, copy it locally for offline playback and verify it:

```sh
cp /mnt/nas/wallpapers/kelp-forest.webm ~/Videos/Wallpapers/
cp /mnt/nas/wallpapers/kelp-forest.webm.sha256 ~/Videos/Wallpapers/
(cd ~/Videos/Wallpapers && sha256sum -c kelp-forest.webm.sha256)
```

Replace the laptop's existing wallpaper startup command with `~/.local/bin/kelp-wallpaper`. For a traditional Hyprland configuration use `exec-once = ~/.local/bin/kelp-wallpaper`; for Lua use `hl.exec_cmd("~/.local/bin/kelp-wallpaper")` inside the existing `hyprland.start` handler. Run the `start` command above to try it immediately.

Video source: <https://www.youtube.com/watch?v=Fy4XV5UK56c>. The video itself is not stored in Git.

## Related configuration and dependencies

The Lua configuration references scripts from [Kelpos Waybar Theme](https://github.com/Otamarau/kelpos-waybar-theme). For the packaged lock-screen assets and setup details, see [Kelpos Hyprlock Theme](https://github.com/Otamarau/kelpos-hyprlock-theme).

Rofi themes and modes remain in `~/.config/rofi`; this repository contains the Hyprland integration and launcher only. Installed applications referenced by startup commands and keybindings include Kitty, Nautilus, Rofi, Hyprpaper, Hyprlock, Waybar, Mako, Playerctl, Cava, Grim, Slurp, wl-clipboard, Cliphist, Greenclip, CopyQ, NetworkManager applet, brightnessctl and WirePlumber. Review startup commands before enabling this configuration on another system.
