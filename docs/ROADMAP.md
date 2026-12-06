# Roadmap

Status: planning. Nothing here runs a game yet.

## Milestones
- [ ] 1. ELF loader: map `libc++_shared.so`, apply relocations, run its constructors
- [ ] 2. Import trampolines + libc layer (see `imports-libcxx.txt`, `imports-libGame.txt`)
- [ ] 3. `dl_iterate_phdr` so C++ exceptions unwind correctly
- [ ] 4. Load the game library, run `JNI_OnLoad` (fake JavaVM / JNIEnv)
- [ ] 5. `implOnInitialSetup`, `implOnActivityCreated` with fake Java objects
- [ ] 6. ANGLE (GLES2/EGL) + window: first frame through `implOnDrawFrame`
- [ ] 7. Asset access (`AAssetManager_*`) over a user-supplied folder
- [ ] 8. Audio (OpenAL Soft, mpg123), input (keyboard, mouse, gamepad)
- [ ] 9. Launcher UI wired to the loader (`launcher/launcher.html`)

## Open questions
- Which calls block on the Rockstar/Social Club callbacks at startup? (stub all, see ARCHITECTURE.md)
- Where does the game read its data from (APK assets, asset packs, or both)?
- Exact JNI callback signatures for the platform-services object.
