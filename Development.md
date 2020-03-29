## Codebase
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

## References
- [FastColoredTextBox.dll](https://www.codeproject.com/Articles/161871/Fast-Colored-TextBox-for-syntax-highlighting-2) ([alt](https://github.com/PavelTorgashov/FastColoredTextBox)): Used by AutoSite (the gui)
- [CommonMark.dll](https://github.com/Knagis/CommonMark.NET): Used by Apricot (and in turn, AutoSite and AutoSite Core)
- Apricot.dll (product of building the Apricot project): Used by AutoSite and AutoSite Core

## Visual Studio
As of writing, AutoSite is compiled and written with Visual Basic 2008 Express Edition. Although it will certainly build in modern Visual Studio, 2008 is used for its lower resource usage and generally higher stability.

## Assembly information and version scheme
![](https://vansire.is-ne.at/g6d6Je.png)
- Version numbers are stored in the Assembly Version fields and are displayed by AutoSite and AutoSite Core.
- For Release Candidate releases, the Description field is presently used. These are also displayed, following the version number.