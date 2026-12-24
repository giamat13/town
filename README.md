# Infinite 3D Village

An endless, procedurally generated village in the browser, built with [three.js](https://threejs.org/) in a single HTML file. No build step and no dependencies to install.

## Run

Serve the folder and open it (an internet connection is needed, since three.js and the models load from CDNs):

```sh
python -m http.server
# http://localhost:8000
```

## Controls

| Input | Action |
|---|---|
| WASD / arrows | Drive around |
| Drag | Look |
| Scroll | Zoom (you can get inside houses) |
| View distance slider | How many chunks are loaded |

## Visual modes

| Mode | Content | Download |
|---|---|---|
| Bloxel | Primitives modelled in code | No assets |
| Toytown (default) | Kenney city models | Small |
| Realia | Poly Haven photoscans and HDRI sky | A few hundred MB |

## How it works

Every cell (road, house, yard, forest, field…) is derived only from its coordinates with a hash and value noise, so the world is infinite and the same on every visit. Chunks are built around the camera and dropped when they leave the view distance.

## Credits

- [three.js](https://github.com/mrdoob/three.js) (MIT)
- Models from [Kenney's Starter Kit City Builder](https://github.com/KenneyNL/Starter-Kit-City-Builder) (CC0)
- Models, textures and HDRI from [Poly Haven](https://polyhaven.com/) (CC0)

These are loaded at runtime and are not included in this repository.

## License

[MIT](LICENSE)
