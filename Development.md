## File Structure
The AutoSite Visual Studio solution is comprised of three projects:

- `Apricot`: AutoSite's core build engine.
- `AutoSite Core`: A barebones console-based application that uses Apricot to build a site. Useful for scripting and more CLI-savvy folk.
- `AutoSite`: The full AutoSite GUI application, made with Winforms.
   - The `dist` folder contains files pertaining to Windows 10 manifests that should be included with each release.
   - The folder also includes AutoSite's icon `autosite.ico` and screenshots used in the readme.
      - Also included is `AutoSitePy.exe`; this is a packaged up (using pyinstaller) version of the legacy AutoSite, and is not necessarily required.

Additionally, the `Documentation` folder at present stores some very rough, incomplete documentation; that itself is an AutoSite site folder.

## References
- [`CommonMark.dll`](https://github.com/Knagis/CommonMark.NET): Used by Apricot (and in turn, AutoSite and AutoSite Core) for Markdown support
- [`FastColoredTextBox.dll`](https://www.codeproject.com/Articles/161871/Fast-Colored-TextBox-for-syntax-highlighting-2) ([alt](https://github.com/PavelTorgashov/FastColoredTextBox)): Used by AutoSite, for the editor
- `Interop.Shell32.dll`: Used by AutoSite (as of RC releases, whether it will be included in the future is tentative) for the Packs feature (References `Shell32.dll` in your Windows install)

The above references can be obtained from their respective sources or a prebuilt release of AutoSite (unless they need updating).

- `Apricot.dll` (product of building the Apricot project): Used by AutoSite and AutoSite Core

## Visual Studio and .NET Framework
As of writing, AutoSite is built and written with *Visual Basic 2008 Express Edition*, though it should build in any version of Visual Studio since. Visual Basic 2008 is used primarily for its more responsive Winforms designer and lighter footprint.

Apricot, AutoSite Core, and AutoSite all presently target *.NET Framework 2.0*.

## Assembly information and version scheme
- Version numbers are stored in the Assembly Version fields and are displayed by AutoSite and AutoSite Core.
- For Release Candidate releases, the Description field is presently used. These are also displayed, following the version number.

![](https://vansire.is-ne.at/g6d6Je.png)