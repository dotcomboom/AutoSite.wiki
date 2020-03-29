The AutoSite Visual Studio solution is comprised of three projects:

- `Apricot`: AutoSite's core build engine.
   - References `CommonMark.dll`.
- `AutoSite Core`: A barebones console-based application that uses Apricot to build a site. Useful for scripting and more CLI-savvy folk.
   - References `Apricot.dll`; and in turn, `CommonMark.dll`.
- `AutoSite`: The full AutoSite GUI application, made with Winforms.
   - The `dist` folder contains files pertaining to Windows 10 manifests that should be included with each release.
   - References are `FastColoredTextBox.dll` and `Apricot.dll`; and in turn, `CommonMark.dll`.
   - The folder also includes AutoSite's icon `autosite.ico` and screenshots used in the readme.
      - Also included is `AutoSitePy.exe`; this is a packaged up (using pyinstaller) version of the legacy AutoSite, and is not necessarily required.

All three projects presently target .NET Framework 2.0 and are written in Visual Basic.

Additionally, the `Documentation` folder at present stores some very rough, incomplete documentation; that itself is an AutoSite site folder.