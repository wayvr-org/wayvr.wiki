WlxOverlay-S comes with a skybox for OpenXR. 

# Turning off Pass-through

Some headsets will show a camera pass-through by default. If skybox is preferred, use the following to disable pass-through:

```bash
echo 'use_passthrough: false' > ~/.config/wlxoverlay/conf.d/passthrough.yaml
```

# Changing the Skybox

We are only allowed to include pieces with specific licenses in the git repo, but feel free to procure your own skybox materiel for personal use!

A custom texture may be set via `~/.config/wlxoverlay/conf.d`:
```bash
echo 'skybox_texture: my-skybox.dds' > ~/.config/wlxoverlay/conf.d/skybox.yaml
```

Criteria:
- Path can be absolute, or relative to `~/.config/wlxoverlay/`.
- File must be DDS (See: [Custom Textures](https://github.com/galister/wlx-overlay-s/wiki/Custom-Textures))
- Image must be an equirectangular (aka "HDRI" or "Spherical 360") image.

# Disable the skybox

```bash
echo 'use_skybox: false' > ~/.config/wlxoverlay/conf.d/skybox.yaml
```