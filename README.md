# ufo-escape
Improved version with AI

A browser game that runs on computers and phones. It started as a copy of [ufo-escape-web](https://github.com/maxmcmxc/ufo-escape-web), the WebGL port of the original [openGL](https://github.com/maxmcmxc/openGL) game; both stay as they are as the legacy versions.

## Play
Serve this folder with any static web server, then open it in a browser:

```
python3 -m http.server
```

Then go to http://localhost:8000. Opening `index.html` directly from disk does not work, because the page loads `scene.json` and the textures.

### Modes
- **Fly (original):** the free-fly camera of the C++ game, with the same speed and Shift ×10 boost.
- **Walk to the UFO:** gravity, jumping and swimming. At the start the saucer flies in and parks above the crates. Get past the fence, climb the crates and jump into the beam to escape: the beam ends too high to be reached from the ground or from the lower crates, only by jumping from the top crate.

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

Differences from the original: the character's face is a drawn stand-in for the photo texture, there is no music, and walk mode is new. The saucer's arrival brings back the intro of `kinematicSaucer()`, which is commented out in the C++ code, at the ×3 scale it used. The sky is night blue instead of black so the saucer shows against it, and the beam is drawn see-through.

## Rebuild after changing the C++ scene
On Linux, with `g++ libglu1-mesa-dev libsdl2-dev imagemagick pngquant` installed:

```
tools/build.sh /path/to/openGL
```

If you change the drawing sequence in the original `base.cpp`, make the same change in `main()` in `tools/capture.cpp`.
