This `.vscode/tasks.json` file has an added AutoSite Core task. 
```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "AutoSite Core",
            "type": "process",
            "command": "C:/Users/coolt/Nextcloud/Programming/VB.NET/AutoSite XL/git/AutoSite/bin/Debug/AutoSite Core.exe",
            "problemMatcher": [],
            "group": {
                "kind": "build",
                "isDefault": true
            }
        }
    ]
}
```
It can be started with CTRL+SHIFT+B in a workspace, where the workspace is the site folder.
![](https://cdn.discordapp.com/attachments/631560064804847616/704154905736249374/unknown.png)