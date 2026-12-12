# FdF

A wireframe viewer in C that turns a text height map into a 3D model you can rotate, zoom, recolour and wrap around a globe.

![A 723,200-point world height map on the globe projection, turned in 45 degree steps](docs/images/demo.gif)

## About

FdF ("fil de fer", wireframe) is a 42 school graphics project. The program reads a grid of altitudes from a `.fdf` file, projects every point to the screen and connects neighbours with lines. It is written in C on MiniLibX, which only provides a window and a pixel buffer, so the rotation matrix, the projections, the line drawing and the colour gradients are all implemented by hand.

Beyond the required isometric view, this version adds dimetric and trimetric views, a free-rotation mode, a globe projection that maps the grid onto a sphere, and an altitude-based terrain colour profile.

| Isometric, terrain colours | Globe, terrain colours |
|---|---|
| ![World height map in isometric projection](docs/images/world_isometric_terrain.png) | ![World height map wrapped around a sphere](docs/images/world_globe_terrain.png) |
| ![The 42 map in isometric projection](docs/images/isometric_wire.png) | ![Coarse world map on the globe projection](docs/images/sphere_wire.png) |

The world maps above are `test_maps/MGDS_WHOLE_WORLD_OCEAN1_M.fdf` (45,440 points); the small one is `test_maps/42.fdf`.

## Features

- Five views: isometric, dimetric, trimetric, free rotation and globe
- Rotation around all three axes and panning in free mode
- Zoom and adjustable altitude scale
- Per-point colours read from the map (`altitude,0xRRGGBB`), blended along each line
- Terrain colour profile that colours points by altitude: sea, lowland, hills, mountains, snow
- On-screen panel with the current angles, offsets, projection, colour profile and point count
- Window size chosen at build time: 1080p, 1440p or 2160p
- Input checks: file extension and equal row lengths

## How it works

```mermaid
flowchart LR
    F[".fdf file"] --> V["check_file<br/>extension, row lengths"]
    V --> P["parser<br/>points into a growable array"]
    P --> M["t_map<br/>points + view state"]
    K["key press"] --> M
    M --> C["conf_map<br/>works on a copy of the points"]
    C --> O["colorize → centre → scale → rotate → move to screen centre"]
    C --> S["globe: colorize → hide far side → map to sphere → rotate → scale"]
    O --> D["draw_map<br/>line to right and lower neighbour"]
    S --> D
    D --> W["image buffer → window"]
```

- **Parsing.** Points are appended to a small generic growable array (`srcs/resizableArray.c`), so the map size does not need to be known up front.
- **Transform pipeline.** The original points are never modified. Every redraw copies them, applies the current colour profile, scale and rotation, draws the result and frees the copy.
- **Rotation.** One 3D rotation matrix is built from the X, Y and Z angles (`srcs/matrixUtils.c`). The fixed views are just preset angles: isometric is 35/-45/0, dimetric 42/7/0, trimetric 45/30/60.
- **Globe.** Columns become longitude and rows become latitude. The radius is `width / 2π` plus the scaled altitude, so mountains stick out of the sphere. Points on the far side are hidden.
- **Lines.** Each line is stepped pixel by pixel between its end points while the red, green and blue channels are interpolated, which produces the gradients.

The window is redrawn only when a key is pressed.

## Build and run

Linux with X11 only. You need `cc`, `make`, `git` and the X11 development headers:

```bash
sudo apt install build-essential git libx11-dev libxext-dev
```

```bash
git clone --recurse-submodules https://github.com/Tuncayarda/Fdf.git
cd Fdf
make
./fdf test_maps/42.fdf
```

The first build downloads MiniLibX from `42Paris/minilibx-linux` into `libs/`, so it needs network access. Libft, get_next_line and ft_printf come in as submodules.

| Target | Window size |
|---|---|
| `make` | 1920x1080 |
| `make 2k` | 2560x1440 |
| `make 4k` | 3840x2160 |

On start the program prints its checks:

```
$ ./fdf test_maps/42.fdf
Checking file name...
Opening file test_maps/42.fdf
Checking map format...
OK!
```

## Controls

| Key | Action |
|---|---|
| `1` `2` `3` | Isometric, dimetric, trimetric |
| `4` | Globe |
| `0` | Free rotation |
| `W` / `S` | Rotate around X, 5 degrees per press (free mode) |
| `A` / `D` | Rotate around Y (free mode); turn the globe in 45 degree steps (globe) |
| `Q` / `E` | Rotate around Z (free mode) |
| Arrow keys | Pan by 100 pixels (free mode) |
| `Z` / `X` | Zoom in / out |
| `C` / `V` | Flatten / exaggerate altitude |
| `T` / `N` | Terrain colours / colours from the file |
| `Esc` | Quit |

Large maps open zoomed in. Press `X` several times to bring them into view; the world map above needed eleven presses and three presses of `C`.

## Map format

One row of the grid per line, values separated by spaces. Each value is an integer altitude, optionally followed by a colour:

```
0  0 10 10  0
0 10 20,0xFF0000 10  0
0  0 10 10  0
```

All rows must have the same number of values. `test_maps/` contains 57 sample maps, from a few points up to large terrain data sets.

## Project structure

```
inc/        fdf.h (types, limits), colors.h
srcs/       parser and file checks, map transforms, drawing, key handling, menu
libs/       libft, get_next_line, ft_printf (submodules)
test_maps/  sample height maps
docs/       images used in this README
```

## Known limitations

- **Linux only.** The code uses X11 key symbols and the Makefile links against the Linux MiniLibX.
- **Map paths may contain only one dot.** The extension check looks at the first `.` in the path, so `./fdf ./test_maps/42.fdf` and `../map.fdf` are rejected with `Wrong file extension!!!`. Run the program with a plain relative path as shown above.
- **Filled polygons are not implemented.** The `F` and `H` keys and an `isfilled` flag exist, but `fill_triangle` is an empty function.
- **No automatic fit.** The initial zoom is fixed, so big maps start off-screen.
- **Globe rotation is limited** to four positions (0, 45, 90 and 135 degrees).
