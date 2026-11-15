# ZhiXu controller fix

Keeps USB `045e:028e`, manufacturer `ZhiXu`, connected and corrects its
stick/D-pad swap through a virtual Xbox 360 pad. Set the back switch to Windows.
Other USB identities are unsupported; D-pad Left can still fail in hardware.

With `python-evdev` installed:

```sh
sudo ./install.sh
systemctl status 'zhixu-pad@*'
```

Remove with `sudo ./install.sh --uninstall`.

If upgrading from the old patched xpad, remove it first:

```sh
sudo pacman -Rns xpad-dkms-git
sudo systemctl disable --now zhixu-controller-ensure-xpad-mode.service
sudo rm -f /etc/systemd/system/zhixu-controller-ensure-xpad-mode.service \
  /usr/local/sbin/zhixu-controller-ensure-xpad-mode \
  /etc/udev/rules.d/99-zhixu-controller-xpad-mode.rules
```

Remove `usbcore.quirks=057e:2009:ik` from the kernel command line and reboot
before installing.

## Optional mouse mode

Needs AntiMicroX. The guard pauses it during Steam games; wrap other games
with `game-with-controller COMMAND [ARG ...]`.

```sh
install -Dm644 antimicrox/desktop.gamecontroller.amgp ~/.config/antimicrox/desktop.gamecontroller.amgp
install -Dm755 scripts/controller-mouse-game-guard ~/.local/bin/controller-mouse-game-guard
install -Dm755 scripts/controller-mouse-toggle.sh ~/.local/bin/controller-mouse-toggle
install -Dm755 scripts/game-with-controller.sh ~/.local/bin/game-with-controller
install -Dm644 -t ~/.config/systemd/user systemd/controller-mouse.service systemd/controller-mouse-game-guard.service
systemctl --user daemon-reload
systemctl --user enable --now controller-mouse.service controller-mouse-game-guard.service
```

`controller-mouse-toggle` toggles it. For Lutris, set **Command prefix** to
`/home/YOUR_USER/.local/bin/game-with-controller`.
If `antimicrox --list` reports a different GUID, update the profile and
`controller-mouse.service`.
