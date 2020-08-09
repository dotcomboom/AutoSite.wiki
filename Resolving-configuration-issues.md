![](https://vansire.is-ne.at/hAtBR4.png)

**Symptom:** *Configuration system failed to initialize.* error at startup

**Solution:** Remove the AutoSite configuration folder.

- 2000/XP: Delete `C:\Documents and Settings\[username]\Local Settings\AutoSite`
- Post-XP: Delete `%localappdata%\AutoSite`
   - Command-line method: `rmdir /s /q %localappdata%\AutoSite`

Starting the program again will remake it.