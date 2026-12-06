# Launcher protocol (WebView2)

Page -> host (`chrome.webview.postMessage`):
- `{type:"ready"}`
- `{type:"pickFolder"}`
- `{type:"saveSettings", settings:{language,fullscreen,vsync,scale,controls,showlog}}`
- `{type:"play", folder, settings}`

Host -> page (`webview.PostWebMessageAsJson`):
- `{type:"folder", path, ok, missing:[...]}`
- `{type:"progress", value:0..1, text}`
- `{type:"log", text}`
- `{type:"settings", settings:{...}}`
- `{type:"version", value}`
- `{type:"error", text}`

Open the file in a normal browser to see a simulated preview.
