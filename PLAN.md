# move

A replacement for the old window manager. `move` is a small Swift binary that runs in the
background under launchd, registers hotkeys from a YAML file and moves the
focused window to a frame on its current screen.

## Config

The file lives at `~/.config/move/config.yaml`, symlinked from `~/.dotfiles`.

```yaml
bindings:
  cmd+shift+1:      { w: 1/2, h: 1 }
  cmd+shift+2:      { x: 1/2, w: 1/2, h: 1 }
  cmd+return:       { w: 1, h: 1 }
  cmd+shift+return: { w: 3/4, h: 1, center: true }
```

### Shortcuts

- Modifiers come first in any order, then exactly one key, joined with `+`.
  Everything is lowercase.
- Modifiers are `cmd`, `shift`, `alt` (alias `opt`) and `ctrl`.
- Keys are letters, digits, `return` (alias `enter`), `space`, `tab`,
  `escape`, `left`, `right`, `up`, `down` and `f1` to `f12`.
- Shortcuts match physical key positions. Digits and `return` sit in the same
  place on every layout.

### Frames

- `w` and `h` are required. `x` and `y` default to 0.
- Values are fractions of the screen's usable area, which leaves out the menu
  bar and the Dock. A value can be written as `1/2`, `0.5` or `1`, and must be
  between 0 and 1.
- `center: true` sets `x` to `(1 - w) / 2` and `y` to `(1 - h) / 2`. Setting
  `center` together with `x` or `y` is an error.
- `x + w` and `y + h` must not be greater than 1.
- Frames are rounded to whole pixels by rounding each edge, not each size. Two
  frames that share an edge, like the two halves, meet exactly with no gap or
  overlap, even on an odd screen width.

### Errors and reload

- Errors name the binding and the problem: an unknown modifier or key, two
  keys in one shortcut, a missing `w` or `h`, a value out of range, or an
  unknown field.
- Two shortcuts that are the same after normalizing, such as `cmd+shift+1` and
  `shift+cmd+1`, are an error. Exact duplicate YAML keys must also be an
  error. Check during the build whether Yams rejects them, and if it doesn't,
  detect them in `move`.
- `move check` validates the config and exits without registering anything.
- `move` watches the config file and reloads it when it changes. Editors often
  save by replacing the file, so the watcher reopens it after a rename or
  delete. If a reload fails, the old bindings stay active and the error goes
  to the log.

## How it works

1. Hotkeys: Carbon `RegisterEventHotKey`. It needs no permission. If another
   app owns a shortcut, registration fails and `move` logs it.
2. Window: `NSWorkspace.frontmostApplication`, then its focused window through
   the Accessibility API.
3. Screen: the screen that contains the window's center, using its
   `visibleFrame`.
4. Coordinates: AppKit measures from the bottom left of the main screen and
   Accessibility measures from the top left. One tested function converts
   between them.
5. Move: set size, then position, then size again, because some apps clamp the
   size while the window is still on the old screen. Turn off
   `AXEnhancedUserInterface` during the move and restore it after, because
   Chrome and Electron apps animate or ignore the change while it is on.
6. Run loop: `NSApplication` with the `.accessory` activation policy, so there
   is no Dock icon or menu bar item.

## Accessibility permission

- macOS ties the permission to the code signature, and an ad-hoc signed binary
  loses it on every rebuild.
- Install to a fixed path, `~/.local/bin/move`, and sign with a self-signed
  code signing certificate created once in Keychain Access. The permission
  then survives rebuilds.
- On startup, call `AXIsProcessTrustedWithOptions` with the prompt option, and
  log clearly when the permission is missing.

## launchd

- `local.move.plist` with `RunAtLoad`, and `KeepAlive` set to restart only
  after a crash. Logs go to `~/Library/Logs/move.log`.
- launchd doesn't expand `~`, so the plist uses absolute paths. It can live in
  `~/.dotfiles` and be symlinked into `~/Library/LaunchAgents`.
- `make install` builds with `swift build -c release`, signs and copies the
  binary, then runs `launchctl bootout` and `launchctl bootstrap
  gui/$(id -u)`. `make uninstall` reverses it.

## Layout

```
Package.swift                  executable target, depends on Yams
Sources/move/main.swift        subcommands (run, check), startup
Sources/move/Config.swift      decoding, validation, shortcut parsing
Sources/move/HotKeys.swift     Carbon registration and dispatch
Sources/move/Windows.swift     Accessibility lookup and move
Sources/move/Geometry.swift    fraction to pixels, coordinate flip
Tests/moveTests/               config and geometry tests
local.move.plist, config.example.yaml, Makefile, README.md
```

## Testing

- Unit tests for config parsing: valid files, each error case, shortcut
  normalization and fraction formats.
- Unit tests for geometry: rounding on odd widths, `center`, and a second
  screen above or to the left of the main one, where coordinates are negative.
- Manual checks of each shortcut with Finder, a browser, an Electron app and
  Terminal, on one screen and on two.

## Out of scope

Cycling sizes on repeated presses, gaps, named layouts, moving windows between
screens and native full screen.
