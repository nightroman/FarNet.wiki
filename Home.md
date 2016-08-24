# ![FarNet](https://raw.githubusercontent.com/wiki/nightroman/FarNet/images/FarNetLogo.png) FarNet Wiki

FarNet is the Far Manager platform for .NET modules and Windows PowerShell.

Far Manager is a file manager for Microsoft Windows. In addition to file system
tools it provides the console command line, file viewer, and text editor with
syntax highlighting.

Far Manager is also the platform for numerous plugins. Plugins can be created
using its C and Pascal API or using wrappers which allow development in other
languages.

FarNet is such a wrapper. It exposes the .NET API in object oriented way and
provides the runtime infrastructure for its modules.

One of the modules is PowerShellFar. It implements the Windows PowerShell host
and turns Far Manager into the console based integrated scripting environment.

----

* [[Far Manager]]

The project FarNet is the framework itself and the family of modules and tools

* [[FarNet]] - .NET API for Far Manager and the runtime infrastructure for modules
* [[PowerShellFar]] - Windows PowerShell host, scripts, modules, and more
* [[RightWords]] - Spell-checker and thesaurus in editors and editor controls
* [[FolderChart]] - Folder item sizes in a chart with some interaction
* [[RightControl]] - Makes editor actions to work like in other editors
* [[CopyColor]] - Copy text with syntax highlighting to clipboard
* [[Vessel]] - View/Edit/Save/SELect - file history tools
* [[Drawer]] - Editor color drawers
* [FSharpFar](https://github.com/nightroman/FarNet/blob/master/FSharpFar/README.md) - F# interactive, scripting, and editor services.

*HelpDown* - tools for composing Far Manager help in markdown

* [HtmlToFarHelp](https://github.com/nightroman/FarNet/tree/master/HelpDown/HtmlToFarHelp) - Converts HTML files to Far Manager HLF files
* [MarkdownToHtml](https://www.nuget.org/packages/MarkdownToHtml) - Converts markdown files to HTML files

For building FarNet on your own

* [[How to build FarNet]]
