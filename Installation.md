## Dependencies

- krita (5.2.x or later)
- python (3.11/3.12)
- python-pyqt5
- qt5-base
- python-pyqtgraph (includes NumPy)
- python-pyautogui
- libspnav
- spacenavd

## Installation (Currently Linux-only)

**Zip**: Unpack to `~/.local/share/krita/pykrita/`.

**Git**: `cd ~/.local/share/krita/pykrita/ && git clone https://github.com/Totem-FPV/Krita_SpaceMouse.git`.

**Enable**: In Krita, go to `Settings > Configure Krita > Python Plugin Manager`, enable "SpaceMouse Plugin", restart Krita.

**Add Docker**: `Settings > Dockers > SpaceMouse Controls`.

**Note**: Buttons in spnav, including modifier keys, must pass through as normal buttons. Setting Shift key to Shift in spnavcfg will remove all functionality from that key in Krita.
