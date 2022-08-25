
[.NET SDK]: https://dotnet.microsoft.com/learn/dotnet/hello-world-tutorial/intro

FarNet provides the .NET API for Far Manager and the runtime infrastructure for
its modules. The API is exposed in comfortable object oriented way and most of
tedious programming is done internally.

FarNet, as the platform for .NET modules, is installed in the first place.

---

How to install and update FarNet and modules:\
https://github.com/nightroman/FarNet#readme

---
### FarNet modules

FarNet modules are .NET assemblies using FarNet API provided by `%FARHOME%\FarNet\FarNet.dll`.

FarNet API documentation is included as `FarNetApi.chm`.

---
### Create a module from FarNet.template

With [.NET SDK] 6 installed with Visual Studio or manually, the easiest way
to create module projects is using `FarNet.template` from the NuGet gallery.
See [FarNet module template](https://github.com/nightroman/FarNet.template#readme) for the instructions.

Projects created from the template can be used for development and debugging in
VSCode as well as in Visual Studio.

With the template you avoid several manual steps described next.

---
### Create a module manually

The steps to create a module and see how it works:

- In Visual Studio create a .NET class library project `Hello`.
- Add a reference to `%FARHOME%\FarNet\FarNet.dll`.
- Create the class `Hello` (see examples below).
- Compile the assembly `Hello.dll`.
- Create the module folder `%FARHOME%\FarNet\Modules\Hello`.
- Copy `Hello.dll` to the module folder.
- Start (restart) Far Manager.
- Open the plugin menu (<kbd>F11</kbd>), see the item `Hello...`.
- Select the item, it shows a dialog box with `Hello...`.

---
### Two module kinds

**Simple modules**

The above steps create a simple module. It is usually a single assembly with no
included dependencies, i.e. other assemblies copied to the module folder. And
the module folder does not contain the file `<Module>.deps.json`.

Simple modules are loaded by `Assembly.LoadFrom` with a simple assembly resolver.

Simple modules with included dependencies often work fine, too. But the
assembly resolver may choose an assembly with the same name from another
module. This may or may not work well depending on assembly versions.

**Modern modules**

These modules are loaded using `AssemblyLoadContext` when `<Module>.deps.json` exists.

ALC way is more reliable, dependencies are resolved by the deps files.
Also, in theory it is possible to unload ALC modules (cool but not yet).

How to build:

- in a project file add `<EnableDynamicLoading>true</EnableDynamicLoading>`
- check project dependencies: nuget / projects, private (included) or not
- post-build publish to the module directory using `dotnet publish`
- keep all generated json files for loading with ALC

---
### Sample code

"Hello" in C#, shown as the item "Hello" in Far Manager plugin menus (<kbd>F11</kbd>)

```csharp
using System;
using FarNet;

[ModuleTool(Name = "Hello.C#", Options = ModuleToolOptions.AllMenus, Id = "f584e496-b801-4df3-be4f-2848d3a6e77c")]
public class Hello : ModuleTool
{
    public override void Invoke(object sender, ModuleToolEventArgs e)
    {
        Far.Api.Message("Hello from C# module!");
    }
}
```

The same in F#

```fsharp
module Test
open FarNet

[<ModuleTool(Name = "Hello.F#", Options = ModuleToolOptions.AllMenus, Id = "cc0ecb2f-552a-4fe4-90f0-227077386890")>]
type FSharpTool () =
    inherit ModuleTool ()
    override __.Invoke (_, e) =
        Far.Api.Message "Hello from F# module!"
```

---
### More samples

[Backslash](https://github.com/nightroman/FarNet/tree/master/Modules/Backslash)

* Escapes and unescapes \ and " in editor selection with \

[EditorKit](https://github.com/nightroman/FarNet/tree/master/EditorKit)

* Supports `.editorconfig` files
* Trims line ends on saving a file
* Sets tabs expansion mode and indentation size

[FarNet.Demo](https://github.com/nightroman/FarNet/tree/master/Modules/FarNet.Demo)

* Host class (not pre-loaded)
* Menu tool class (all areas)
* Command class (prefix `Demo:`)
* Explorer class (.resources panel)
* Settings classes (various settings)
* Module help files (.hlf, English and Russian)
* Localized module resources (English and Russian)

[TryPanelCSharp](https://github.com/nightroman/FarNet/tree/master/Modules/TryPanelCSharp)

* Explorer creating and deleting virtual files
* Related panel with some user interaction
* Plugin menu item which opens the panel

[TryPanelFSharp](https://github.com/nightroman/FarNet/tree/master/FSharpFar/samples/TryPanelFSharp)

* The same module as above but written in F#.
* With FSharpFar this code can be used as a script.

[IronPythonFar](https://github.com/nightroman/FarNet/tree/master/Modules/IronPythonFar)

* Scripting in Python using IronPython 3.
* It is simple but may be useful for Python developers.
