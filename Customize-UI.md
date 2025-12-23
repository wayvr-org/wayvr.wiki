# WlxOverlay-S UI Customization

## Disable Sets

Instead of sets, have overlays on the bottom of the watch


`echo 'single_set_mode: true' > ~/.config/wlxoverlay/conf.d/single_set_mode.yaml`

(Delete the file to undo)

## Disable Grab Help

Hide the new help overlay that appears while grabbing


`echo 'hide_grab_help: true' > ~/.config/wlxoverlay/conf.d/hide_grab_help.yaml`

(Delete the file to undo)

## Custom colors

Changing the colors of WlxOverlay-S can be done via the configs.

Create `~/.config/wlxoverlay/conf.d/theme.yaml` as such:

```yaml
color_accent: "#008cff"
color_danger: "#ff3300"
color_faded: "#668299"
```

## Custom timezones, 12 vs 24-hour clock

These are not done via the GUI system, but via the regular config.

Create `~/.config/wlxoverlay/conf.d/clock.yaml` as such:

```yaml
timezones:
- "Europe/Oslo"
- "America/New_York"

clock_12h: false
```

Once this file is created, the various settings in custom UI that accept the `_timezone` property will use these custom alternate timezones (instead of the default set, which are selected as major ones on different continents from your current actual timezone).

The first timezone is selected with `_timezone="0"`, the second with `_timezone="1"`, and so on.

There is usually no need to specify your own local timezone in here; omitting `_timezone` from a `_source="clock"` Label will display local time.

## Customizing keyboard, watch, etc

Place custom XML files under `~/.config/wlxoverlay/theme/gui`

The default XML files can be found in [src/assets/gui](https://github.com/galister/wlx-overlay-s/tree/main/wlx-overlay-s/src/assets/gui).

The `uidev` utility is provided for testing UI elements outside of VR:

```sh
cd uidev
TESTBED=../wlx-overlay-s/src/assets/gui/watch.xml cargo run
```

## Adding custom overlay panels

Place the XML file and assets for your custom panel under `~/.config/wlxoverlay/theme/gui`

Make sure that the name you choose doesn't override an existing, built-in overlay: [src/assets/gui](https://github.com/galister/wlx-overlay-s/tree/main/wlx-overlay-s/src/assets/gui)

Add your overlay to the `custom_panels` setting via `conf.d`:

Example for an XML named `my-panel.xml`:


```yaml
# ~/.config/wlxoverlay/conf.d/panels.yaml

custom_panels:
  - "my-panel"
```

Your new panel will show up on the overlay list in Edit Mode.

## WayVRCtl

`wayvrctl` is a CLI tool to interact with WlxOverlay and WayVR.

Install: `cargo install --git https://github.com/galister/wlx-overlay-s.git wayvrctl`

For a full list of commands, see: `wayvrctl --help` and `wayvrctl panel-modify --help`.

Examples:
```sh
# Set the text on <label id="mylabel" .. /> from mypanel.xml to "It works!":
wayvrctl panel-modify mypanel mylabel set-text "It works!"

# Change the image of an <image> element:
wayvrctl panel-modify mypanel myimage set-image /tmp/album-art.png

# Adjust multiple elements at the same time (more efficient than multiple calls):
echo '
panel-modify mypanel now_playing_title set-color "#ff0000"
panel-modify mypanel now_playing_artist set-color "#00ff00"
panel-modify mypanel now_playing_album set-color "#0000ff"
' | wayvrctl batch
```

## Basic UI Elements (Wgui)

The available widgets and their attributes are documented at: [wgui/doc/widgets.md](https://github.com/galister/wlx-overlay-s/blob/main/wgui/doc/widgets.md)

## Custom UI Elements (Wlx)

An up-to-date list of custom functions, see [wlx-overlay-s/src/gui/README.md](https://github.com/galister/wlx-overlay-s/blob/main/wlx-overlay-s/src/gui/README.md)