# kanatad

A systemd service for running [kanata](https://github.com/jtroo/kanata) as a background daemon, packaged for Arch Linux.

kanata is a cross-platform keyboard remapper. `kanatad` starts it at boot with a user's config file, so your remaps are active without having to launch kanata by hand.

## How it works

The package installs a single templated unit, `kanatad@.service`. The instance name is a **username**, and the service loads that user's config from:

```
/home/<username>/.config/kanata/config.kbd
```

So `kanatad@alice.service` runs kanata with `/home/alice/.config/kanata/config.kbd`. The service starts at boot (`multi-user.target`) and is restarted automatically if kanata exits.

## Requirements

- Arch Linux (or an Arch-based distro)
- [`kanata-bin`](https://aur.archlinux.org/packages/kanata-bin) (AUR)
- `systemd`

## Installation

```sh
git clone https://github.com/c-macgillivary/kanatad.git
cd kanatad
yay -Bi .
```

`yay -Bi .` builds the local PKGBUILD and pulls in `kanata-bin` from the AUR automatically.

If you'd rather use `makepkg`, install `kanata-bin` first. `makepkg -s` only resolves dependencies from the official repos, not the AUR:

```sh
yay -S kanata-bin   # or build it manually
makepkg -si
```

## Usage

1. Create your kanata config at `~/.config/kanata/config.kbd`. See the [kanata configuration guide](https://github.com/jtroo/kanata/blob/main/docs/config.adoc) for the syntax.

2. Enable and start the service for your user:

   ```sh
   sudo systemctl enable --now kanatad@$USER.service
   ```

### Common commands

| Task | Command |
| --- | --- |
| Check status | `systemctl status kanatad@$USER` |
| Apply config changes | `sudo systemctl restart kanatad@$USER` |
| View logs | `journalctl -u kanatad@$USER -f` |
| Stop until next boot | `sudo systemctl stop kanatad@$USER` |
| Disable at boot | `sudo systemctl disable kanatad@$USER` |

## Configuration

### Per-device settings with `/etc/default/kanatad`

The unit loads environment variables from `/etc/default/kanatad` if that file exists (the service works fine without it). kanata reads environment variables directly, so you can use one shared config across several machines and change its behaviour on each one with kanata's [`environment`](https://github.com/jtroo/kanata/blob/main/docs/config.adoc) blocks.

For example, to use the same config on two machines where one has alt and meta physically swapped, set this on the machine with the swapped keys:

```
# /etc/default/kanatad
ALT_HARDWARE_LAYOUT=true
```

```lisp
;; ~/.config/kanata/config.kbd
(environment (ALT_HARDWARE_LAYOUT "")
  (defsrc
    ;; ...
    lmet rmet alt ralt
  )
)

(environment (ALT_HARDWARE_LAYOUT "true")
  (defsrc
    ;; ...
    alt ralt lmet rmet
  )
)
```

Each block is used only when the variable matches its value exactly. The `""` block also matches when the variable is unset. Values can be any string, and you can have as many blocks for one variable as you need, for example `""`, `"true"` and `"1"` side by side, one per kind of machine. If the variable is set to a value that no block matches, none of the blocks are used, so the config has no `defsrc` and kanata will fail to start.

Layers map keys by position against `defsrc`. Reordering keys, as in this example, keeps the same number of keys, so your layers can stay outside the `environment` blocks and be shared by both machines. If one machine's `defsrc` has a different set of keys (for example, an extra key), its layers need a matching number of entries, so each block must define its own layers along with its own `defsrc`.

After you change `/etc/default/kanatad`, restart the service to apply it:

```sh
sudo systemctl restart kanatad@$USER
```

## Known issues

- **The service crashes if no config file exists.** If `~/.config/kanata/config.kbd` is missing, kanata exits on start, and because the unit uses `Restart=always`, systemd restarts it repeatedly until it hits the start limit. Workaround: create the config file before enabling the service. A fix is planned.

## Uninstalling

```sh
sudo systemctl disable --now kanatad@$USER.service
sudo pacman -R kanatad
```

Your config in `~/.config/kanata/` is left in place.

## Acknowledgements

All the remapping is done by [kanata](https://github.com/jtroo/kanata) by jtroo. This repo only packages a service to run it.
