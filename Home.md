<img src="https://raw.githubusercontent.com/wiki/nightroman/FarNet/images/FarNetLogo.png" align="right"/>

# FarNet Wiki

FarNet is the Far Manager platform for .NET modules, Windows PowerShell, and F#.

Far Manager is a file manager for Microsoft Windows. In addition to file system
tools it provides the console command line, file viewer, and text editor with
syntax highlighting.

Far Manager is also the platform for numerous plugins. Plugins can be created
using its C and Pascal API or using wrappers for other languages.

FarNet is such a wrapper. It provides the object oriented .NET API and the
runtime infrastructure for FarNet modules.

Major modules:

- *PowerShellFar* implements the Windows PowerShell host and turns Far Manager
  into the unique console based integrated scripting environment.
- *FSharpFar* provides the complete F# scripting tool set portable with Far
  Manager. F# scripts may run in Far Manager and use FarNet API or without
  Far Manager by the included *fsx.exe* tool.

Other modules are various tools.

## FarNet resources

* [Far Manager](https://en.wikipedia.org/wiki/Far_Manager)

Development framework and modules

* [[FarNet]] - .NET API for Far Manager and the platform for modules
* [[PowerShellFar]] - Windows PowerShell host, scripts, modules <sup>(1)</sup>
* [FSharpFar](https://github.com/nightroman/FarNet/blob/master/FSharpFar/README.md) - F# interactive, scripting, and editor services <sup>(2)</sup>

Utility modules

* [EditorKit](https://github.com/nightroman/FarNet/blob/master/EditorKit/README.md) - Uses [EditorConfig](https://editorconfig.org) files for editor configuration
* [[FolderChart]] - Folder item sizes in a chart with some interaction
* [[RightControl]] - Makes editor actions to work like in other editors
* [[RightWords]] - Spell-checker and thesaurus in editors and editor controls
* [[Vessel]] - Smart history of files and folders
* [[CopyColor]] - Copy text with syntax highlighting to clipboard
* [[Drawer]] - Editor color drawers

<sup>(1)</sup> PowerShell modules

* [FarDescription](https://github.com/nightroman/FarDescription/blob/master/README.md) - Descriptions of files and directories
* [FarGit](https://gist.github.com/nightroman/1d4806e4bcd2fae1b852) - Interactive Git commands
* [FarLite](https://github.com/nightroman/FarLite/blob/master/README.md) - LiteDB browser
* [FarMongo](https://github.com/nightroman/FarMongo/blob/master/README.md) - MongoDB browser

<sup>(2)</sup> FSharpFar packages

* [FarNet.FSharp.Charting](https://github.com/nightroman/FarNet.FSharp.Charting) - FarNet friendly FSharp.Charting extension
* [FarNet.FSharp.Data](https://github.com/nightroman/FarNet.FSharp.Data) - FSharp.Data package for FarNet.FSharpFar
* [FarNet.FSharp.PowerShell](https://github.com/nightroman/FarNet.FSharp.PowerShell) - F# friendly PowerShell extension

Scripting in JavaScript

* [ClearScript](https://github.com/nightroman/ClearScript) - experimental working concept

*HelpDown* - tools for composing Far Manager help in markdown

* [HtmlToFarHelp](https://github.com/nightroman/FarNet/tree/master/HelpDown/HtmlToFarHelp) - Converts HTML files to Far Manager HLF files
* [MarkdownToHtml](https://www.nuget.org/packages/MarkdownToHtml) - *Obsolete, use Pandoc instead*

For building FarNet on your own

* [[How to build FarNet]]

## Performance

You may reduce loading times of FarNet assemblies, especially FSharpFar and its fsx.exe,
by the following PowerShell commands using [Invoke-Ngen.ps1](https://www.powershellgallery.com/packages/Invoke-Ngen).
It is recommended to exit Far Manager before, but not required.

```powershell
# get the script once
Install-Script Invoke-Ngen

# run after updates
Invoke-Ngen -Directory <far-home> -Recurse
```
