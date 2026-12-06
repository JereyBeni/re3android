# Architecture (draft)

An ARM64 Android native library is loaded and run on an x86-64 Windows PC.

```
launcher.html (WebView2)  <->  host app (SDL2/GLFW window, settings)
                                   |
                         loader core (C++)
        ELF loader | import trampolines | fake JNI | libc layer
                                   |
                       dynarmic A64 JIT over a flat guest memory block
                                   |
                  guest code: user-supplied game library + libc++_shared
                                   |
        host services: ANGLE (GLES2/EGL), OpenAL Soft, mpg123, files
```

## Guest libraries
Only libraries from the user's own copy of the game are loaded. Nothing from the APK is stored in this repo.

## Entry points the host calls
See `JNI.md`.

## Things that are easy to get wrong
- Guest pointers passed to GL calls must be translated to host pointers (client-side vertex arrays).
- `dl_iterate_phdr` must report every mapped library, or C++ exceptions crash.
- Each guest thread needs its own JIT instance over shared memory.
- bionic struct layouts (`FILE`, `__sF`, `stat`) differ from the host's.

## Not needed
The Flutter UI, Sentry, and the DCC stub library are skipped. The launcher is replaced by `launcher/launcher.html`.
