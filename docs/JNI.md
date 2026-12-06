# JNI surface (from the Java wrapper's native method declarations)

All `static native` in `com.rockstargames.oswrapper.GameNative`; the library is loaded with `System.loadLibrary("Game")`.

## Lifecycle and setup
- `boolean implIsInitialized()`
- `void implOnInitialSetup(DeviceInfo, AssetManager, String[] assetPackNames, String[] assetPackPaths)`
- `void implOnActivityCreated(GamePlatformServices, boolean firstInit)`
- `void implOnActivityDestroyed()`, `implOnPause()`, `implOnResume()`, `implOnLowMemory()`
- `void implOnNetworkChanged(int)`, `implOnPlaylistOpenComplete(boolean, int)`

## Surface and frame
- `void implOnSurfaceCreated()`
- `void implOnSurfaceChanged(Surface, int w, int h)`
- `void implOnSurfaceDestroyed()`
- `void implOnDrawFrame(float dt)`

## Input
- `implOnTouchStart/Move/End(int pointerId, float x, float y)`
- `implOnGamepadButtonDown/Up(int controllerId, int buttonId)`
- `implOnGamepadAxesChanged(int controllerId, float x, float y, float z, float rz, float triggerL, float triggerR)`
- `implOnGamepadCountChanged(int)`, `implOnBackButtonPressed()`, `implOnAccelerometerChanged(float x, float y, float z)`

## Account/cloud callbacks (stub: answer immediately)
`implOnRockstarSetup(String, String)`, `...IdChanged(String)`, `...StateChanged(boolean)`, `...TicketChanged(String)`,
`...GateComplete(int, boolean)`, `...InitialComplete()`, `...SignInComplete()`, `...SignOutComplete()`,
`...CloudDisabledComplete()`, `...AccountDeletionComplete()`

## HTTP
`implOnHttpRequestResponse/Data/Error/Finished`

## Java callbacks the native code makes (names only; signatures unverified)
Platform services: rockstarSignIn, rockstarSignOut, rockstarShowGate, rockstarShowInitial, rockstarShowCloudDisabled,
rockstarAccountDeletion, rockstarInTrial, rockstarRequestReview, rockstarSetLocalePriority, playlistIsPlaying,
isSplashScreenVisible, showSplashScreen, setMovieTextScale, getDeviceLocale.
Also `com/nvidia/devtech/NvUtil` and `DeviceInfo`.
