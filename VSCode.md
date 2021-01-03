## Portable Mode

Here's the desired outcome on Windows:
```
|- VSCode-win32-x64-1.25.0-insider
|   |- Code.exe (or code executable)
|   |- data
|   |   |- user-data
|   |   |   |- ...
|   |   |- extensions
|   |   |   |- ...
|   |- ...
```
***
#### If you want _ctrl+`_ to toggle back and forth, add this to your _keybindings.json_:
```
{ "key": "ctrl+`",          "command": "workbench.action.focusActiveEditorGroup", "when": "terminalFocus" },
{ "key": "ctrl+`",          "command": "workbench.action.terminal.focus", "when": "!terminalFocus" },
```
```
// Place your key bindings in this file to override the defaultsauto[]
[
    {
        "key": "ctrl+shift+1",
        "command": "PowerShell.ShowSessionConsole"
    },
    {
        "key": "ctrl+shift+r",
        "command": "workbench.action.toggleMaximizedPanel"
    },
    {
        "key": "ctrl+]",
        "command": "workbench.action.focusSideBar"
    },
    {
        "key": "ctrl+0",
        "command": "workbench.action.zoomReset"
    },
    {
        "key": "ctrl+numpad0",
        "command": "-workbench.action.zoomReset"
    },
    // Toggle between terminal and editor focus
    {
        "key": "ctrl+D",
        "command": "workbench.action.terminal.focus"
    },
    {
        "key": "ctrl+D",
        "command": "workbench.action.focusActiveEditorGroup",
        "when": "terminalFocus"
    },
    {
        "key": "ctrl+j",
        "command": "editor.action.insertSnippet"
    },
    { 
        "key": "ctrl+shift+x", 
        "command": "workbench.action.terminal.kill" 
    },
    { 
        "key": "ctrl+shift+j", 
        "command": "workbench.action.terminal.focusNext" 
    },
    { 
        "key": "ctrl+shift+k", 
        "command": "workbench.action.terminal.focusPrevious" 
    },
    {
        "key": "ctrl+shift+q",
        "command": "workbench.action.toggleMaximizedPanel"
    }
]
```
#### Change Terminals
```
{ "key": "cmd+shift+left", "command": "workbench.action.terminal.focusNext" },
{ "key": "cmd+shift+right", "command": "workbench.action.terminal.focusPrevious" }
```
***
## Settings.json
```json
{
    "update.channel": "none",
    "window.zoomLevel": -1,
    "editor.formatOnPaste": true,
    "files.defaultLanguage": "powershell",
    "terminal.integrated.shell.windows": "C:\\WINDOWS\\sysnative\\WindowsPowerShell\\v1.0\\powershell.exe",
    "terminal.integrated.cursorStyle": "underline",
    "terminal.integrated.cursorBlinking": true,
    // The number of spaces a tab is equal to. This setting is overriden
    // based on the file contents when `editor.detectIndentation` is true.
    "editor.tabSize": 4,
    // Insert spaces when pressing Tab. This setting is overriden
    // based on the file contents when `editor.detectIndentation` is true.
    "editor.insertSpaces": true,
    // When opening a file, `editor.tabSize` and `editor.insertSpaces`
    // will be detected based on the file contents.
    "editor.detectIndentation": true,
    "editor.formatOnSave": true,
    "editor.minimap.enabled": false,
    "extensions.autoUpdate": false,
    "git.ignoreMissingGitWarning": true,
    "files.autoSave": "afterDelay",
    "powershell.developer.editorServicesLogLevel": "Error",
    "powershell.powerShellExePath": "C:\\WINDOWS\\sysnative\\WindowsPowerShell\\v1.0\\powershell.exe",
    "powershell.scriptAnalysis.enable": true,
    "telemetry.enableCrashReporter": false,
    "telemetry.enableTelemetry": false,
    "update.enableWindowsBackgroundUpdates": false,
    "update.showReleaseNotes": false,
    "powershell.codeFormatting.newLineAfterCloseBrace": false,
    "window.menuBarVisibility": "default",
    "workbench.sideBar.location": "left",
    "powershell.integratedConsole.focusConsoleOnExecute": false,
    "terminal.integrated.rendererType": "dom",
    "editor.formatOnType": true,   
}
```
***
## Offline Mode
#### Below settings can be currently used to enter an offline mode
```json
{
    "telemetry.enableTelemetry": false
    "telemetry.enableCrashReporter": false
    "update.channel": "none"
    "extensions.autoupdate": false
    "extensions.showRecommendationsOnlyOnDemand": true
    "update.showReleaseNotes": false
    "workbench.settings.enableNaturalLanguageSearch": false
    "editor.accessabilitySupport": "off"
}
```
***
## Links

[Performance-Issues](https://github.com/Microsoft/vscode/wiki/Performance-Issues)