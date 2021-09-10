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
    },
    {
        "key":"ctrl+f6",
        "command": "PowerShell.InvokeRegisteredEditorCommand",
        "args" : {"commandName": "Insert.ToDo"},
        "when": "editorTextFocus"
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
    //"update.channel": "none",
    "window.zoomLevel": -1,
    "editor.accessibilitySupport": "off",
    "telemetry.enableCrashReporter": false,
    "telemetry.enableTelemetry": false,
    "files.defaultLanguage": "powershell",
    "terminal.integrated.scrollback": 1000,
    "editor.minimap.enabled": true,
    "git.ignoreMissingGitWarning": true,
    "extensions.autoUpdate": false,
    "powershell.integratedConsole.showOnStartup": true,
    "powershell.scriptAnalysis.enable": true,
    "powershell.enableProfileLoading": true,
    "powershell.codeFormatting.useCorrectCasing": true,
    "editor.formatOnPaste": true,
    "editor.formatOnType": true,
    "editor.defaultFormatter": "ms-vscode.powershell",
    "terminal.integrated.cursorStyle": "line",
    "workbench.startupEditor": "newUntitledFile",
    "terminal.integrated.allowChords": false,
    "terminal.integrated.drawBoldTextInBrightColors": false,
    "terminal.integrated.experimentalLinkProvider": false,
    "terminal.integrated.rendererType": "auto",
    "powershell.codeFormatting.autoCorrectAliases": true,
    "powershell.codeFormatting.pipelineIndentationStyle": "IncreaseIndentationForFirstPipeline",
    "powershell.integratedConsole.suppressStartupBanner": true,
    "powershell.powerShellDefaultVersion": "Powershell 7 (x64)",
    "powershell.promptToUpdatePackageManagement": false,
    "powershell.codeFormatting.trimWhitespaceAroundPipe": true,
    "powershell.codeFormatting.whitespaceBetweenParameters": true,
    //"terminal.integrated.shell.windows": "C:\\WINDOWS\\System32\\WindowsPowerShell\\v1.0\\powershell.exe",
    "terminal.integrated.shell.windows": "H:\\PowerShell-7.1.0-win-x64\\pwsh.exe",
    "remote.SSH.configFile": "H:\\.ssh\\config",
    "powershell.codeFormatting.preset": "OTBS",
    "powershell.codeFormatting.useConstantStrings": true,
    "powershell.powerShellAdditionalExePaths": [
        {
            "exePath": "H:\\PowerShell-7.1.0-win-x64\\pwsh.exe",
            "versionName": "Powershell 7.1.0"
        }
    
    ],
    // "powershell.developer.editorServicesLogLevel": "Diagnostic"
    "powershell.powerShellDefaultVersion": "Powershell 7.1.0"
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