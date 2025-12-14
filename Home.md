[FSharpFar]: https://github.com/nightroman/FarNet/blob/main/FSharpFar#readme
[JavaScriptFar]: https://github.com/nightroman/FarNet/tree/main/JavaScriptFar#readme

<img src="https://raw.githubusercontent.com/wiki/nightroman/FarNet/images/FarNetLogo.png" align="right"/>

# FarNet Wiki

FarNet is the Far Manager platform for .NET modules and scripting in PowerShell, F#, JavaScript.

Far Manager is a file manager for Microsoft Windows. In addition to file system
tools it provides the console command line, file viewer, and text editor with
syntax highlighting.

Far Manager is also the platform for numerous plugins. Plugins may be created
using its C and Pascal API or using wrappers for other languages.

FarNet is such a wrapper. It provides the object oriented .NET API and the
runtime infrastructure for FarNet modules.

Major modules:

- [[PowerShellFar]] implements the PowerShell Core host and turns Far Manager
  into the unique console based integrated scripting environment.
- [FSharpFar] provides the complete F# scripting tool set portable with Far
  Manager. F# scripts may run in Far Manager and use FarNet API or without
  Far Manager by the included *fsx.exe* tool.
- [JavaScriptFar] runs JavaScript scripts in .NET with FarNet API for Far
  Manager. The module is built with Microsoft ClearScript and Google V8
  JavaScript engine.

## FarNet resources

* [Far Manager](https://en.wikipedia.org/wiki/Far_Manager)

Programming framework and modules

* [[FarNet]] - Far Manager .NET API and platform for modules
* [[PowerShellFar]] - PowerShell Core host, scripts, modules <sup>(1)</sup>
* [FSharpFar] - F# interactive, scripting, and editor services <sup>(2)</sup>
* [JavaScriptFar] - scripting in JavaScript with V8 engine

Utility modules

* [GitKit](https://github.com/nightroman/FarNet/blob/main/GitKit/README.md) - Uses [LibGit2Sharp](https://github.com/libgit2/libgit2sharp) for git panels and operations
* [JsonKit](https://github.com/nightroman/FarNet/blob/main/JsonKit/README.md) - JSON file browser and helpers
* [RedisKit](https://github.com/nightroman/FarNet/blob/main/RedisKit/README.md) - Uses `FarNet.Redis` for Redis panels and operations
* [EditorKit](https://github.com/nightroman/FarNet/blob/main/EditorKit/README.md) - Uses [EditorConfig](https://editorconfig.org) files for editor configuration
* [[FolderChart]] - Folder item sizes in a chart with some interaction
* [[RightControl]] - Makes editor actions to work like in other editors
* [[RightWords]] - Spell-checker in editors and editor controls
* [[Vessel]] - Smart history of files and folders
* [[CopyColor]] - Copy text with syntax highlighting to clipboard
* [[Drawer]] - Editor color drawers

Common libraries

* [FarNet.ScottPlot](https://github.com/nightroman/FarNet.ScottPlot) - ScottPlot for .NET modules and scripts in PowerShell, JavaScript, F#
* [FarNet.Redis](https://github.com/nightroman/FarNet.Redis) - StackExchange.Redis PowerShell module and FarNet library
* [FarNet.SQLite](https://github.com/nightroman/FarNet.SQLite) - System.Data.SQLite package for FarNet and PowerShell

<sup>(1)</sup> PowerShell modules

* [FarDescription](https://github.com/nightroman/FarDescription#readme) - Descriptions of files and directories
* [FarLite](https://github.com/nightroman/FarLite#readme) - LiteDB browser
* [FarMongo](https://github.com/nightroman/FarMongo#readme) - MongoDB browser
* [FarNet.Redis](https://github.com/nightroman/FarNet.Redis) - StackExchange.Redis PowerShell module and FarNet library
* [FarNet.ScottPlot](https://github.com/nightroman/FarNet.ScottPlot) - ScottPlot PowerShell module and FarNet library
* [FarNet.SQLite](https://github.com/nightroman/FarNet.SQLite) - System.Data.SQLite package for FarNet and PowerShell
* [FarNet.Stateless](https://github.com/nightroman/FarNet.Stateless) - Stateless library interactive helpers
* (Deprecated) [FarGit](https://github.com/nightroman/FarGit) - Old script module replaced by GitKit

<sup>(2)</sup> FSharpFar libraries

* [FarNet.FSharp.Charting](https://github.com/nightroman/FarNet.FSharp.Charting) - FarNet friendly FSharp.Charting extension
* [FarNet.FSharp.Data](https://github.com/nightroman/FarNet.FSharp.Data) - FSharp.Data package for FarNet.FSharpFar
* [FarNet.FSharp.PowerShell](https://github.com/nightroman/FarNet.FSharp.PowerShell) - F# friendly PowerShell extension
* [FarNet.FSharp.Unquote](https://github.com/nightroman/FarNet.FSharp.Unquote) - Unquote package for FarNet.FSharpFar

Scripting in Python

* [IronPythonFar](https://github.com/nightroman/FarNet/tree/main/Modules/IronPythonFar) - prototype module for Python

*HelpDown* - tools for composing Far Manager help in markdown

* [HtmlToFarHelp](https://github.com/nightroman/FarNet/tree/main/HelpDown/HtmlToFarHelp) - Converts HTML files to Far Manager HLF files

For building FarNet on your own

* [[How to build FarNet]]
