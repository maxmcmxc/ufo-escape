# ufo-escape-web
Web version of OpenGL videogame: a WebGL port of [openGL](https://github.com/maxmcmxc/openGL) that runs in any browser, including on phones.

## Play
Serve this folder with any static web server, then open it in a browser:

```
python3 -m http.server
```

Then go to http://localhost:8000. Opening `index.html` directly from disk does not work, because the page loads `scene.json` and the textures.

### Modes
- **Fly (original):** the free-fly camera of the C++ game, with the same speed and Shift ×10 boost.
- **Walk to the UFO:** gravity, jumping and swimming. Get past the fence and step into the saucer's green beam to escape.

### Controls
| | Keyboard and mouse | Phone |
|---|---|---|
| Move | W A S D, Z Q S D or arrows | drag on the left half |
| Look | mouse (click the game first) | drag on the right half |
| Jump / rise | Space | Jump / Up button |
| Descend (fly) | C or mouse wheel | Down button |
| Run | Shift | |

## How it works
The scene is not modelled by hand. `tools/capture.cpp` compiles the original drawing code (terrain, crates, bunker, water, UFO, character, fence) against stand-ins for the OpenGL calls, runs it once and saves every triangle with its texture, colour and transparency to `scene.json`. `index.html` replays them with WebGL 2 in the same order, so the scene matches the native game, including the terrain generated with `rand()`.

Differences from the original: the character's face is a drawn stand-in for the photo texture, there is no music, and walk mode is new.

## Rebuild after changing the C++ scene
On Linux, with `g++ libglu1-mesa-dev libsdl2-dev imagemagick pngquant` installed:

```
tools/build.sh /path/to/openGL
```

If you change the drawing sequence in the original `base.cpp`, make the same change in `main()` in `tools/capture.cpp`.
