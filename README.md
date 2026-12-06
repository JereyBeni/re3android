# re3android

Experimental loader that runs an Android ARM64 native game library on a Windows x86-64 PC,
by emulating the CPU with a JIT and replacing the Android platform layer (GLES, EGL, audio, JNI, assets)
with PC equivalents.

**Status: planning / early. Nothing runs a game yet.** See [docs/ROADMAP.md](docs/ROADMAP.md).

## Legal
- This is an unofficial fan project. It is not affiliated with or endorsed by any game publisher.
- **This repository contains no game files**: no APK, OBB, `.so`, `.dex`, assets, or anything extracted from them.
  You must provide your own legal copy of the game. `.gitignore` blocks these file types on purpose.
- Do not open issues or pull requests that attach game files.

## Planned stack
dynarmic (ARM64 JIT), ANGLE (GLES2/EGL), OpenAL Soft, mpg123, SDL2 or GLFW, WebView2 for the launcher.

## Layout
- `launcher/launcher.html`: HTML launcher UI (settings, folder picker, progress)
- `src/`: loader source (placeholder)
- `docs/`: roadmap, architecture, JNI surface, import checklists, launcher protocol

## Build
```
cmake -S . -B build
cmake --build build
```
The current build only produces a placeholder executable.

## License
MIT for this repository's own code (see LICENSE). Third-party libraries keep their own licenses.
