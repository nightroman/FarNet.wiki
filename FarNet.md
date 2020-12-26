
[.NET SDK]: https://dotnet.microsoft.com/learn/dotnet/hello-world-tutorial/intro

FarNet provides the .NET API for Far Manager and the runtime infrastructure for
its modules. The API is exposed in comfortable object oriented way and most of
tedious programming is done internally.

FarNet, as the platform for .NET modules, is installed in the first place.

*.NET Core is not supported at the moment*, see [#16](https://github.com/nightroman/FarNet/issues/16).

---

Distributed as the NuGet package [FarNet](https://www.nuget.org/packages/FarNet)

- [How to download and install](https://github.com/nightroman/FarNet#readme)

---
### FarNet API

FarNet API exposes Far Manager object model for .NET modules. FarNet modules
are standard .NET assemblies (.dll) with references to:

- *Far Manager\FarNet\FarNet.dll* - required, FarNet API
- *Far Manager\FarNet\FarNet.Tools.dll* - optional, helper tools
- *Far Manager\FarNet\FarNet.Settings.dll* - optional, module settings

FarNet API documentation is included to the package as *FarNetApi.chm*.

---
### Create a module from FarNet.template

With [.NET SDK] installed with Visual Studio 2017+ or manually, the easiest way
to create module projects is using *FarNet.template* from the NuGet gallery.
See [FarNet module template](https://github.com/nightroman/FarNet.template#readme) for the instructions.

Note that projects created from the template can be used for development and
debugging in VSCode as well as in Visual Studio.

With the template you avoid several manual steps described next.

---
### Create a module manually

The steps to perform in order to create a module and see how it works:

- In Visual Studio create a .NET class library project *Hello*.
- Add a reference to *"Far Manager\FarNet\FarNet.dll"*.
- Create the class `Hello` (see examples below).
- Compile the assembly *Hello.dll*.
- Create the module folder *"Far Manager\FarNet\Modules\Hello"*.
- Copy *"Hello.dll"* to the module folder.
- Start (restart) Far Manager.
- Open the plugin menu (<kbd>F11</kbd>), see the item *"Hello..."*.
- Select the item, it shows a dialog box with *"Hello..."*.

---
### Sample code

"Hello" in C#, shown as the item "Hello" in Far Manager plugin menus (<kbd>F11</kbd>)

```CSharp
using System;
using FarNet;

[System.Runtime.InteropServices.Guid("f584e496-b801-4df3-be4f-2848d3a6e77c")]
[ModuleTool(Name = "Hello.C#", Options = ModuleToolOptions.AllMenus)]
public class Hello : ModuleTool
{
    public override void Invoke(object sender, ModuleToolEventArgs e)
    {
        Far.Api.Message("Hello from C# module!");
    }
}
```

The same in F#

```FSharp
module Test
open FarNet

[<System.Runtime.InteropServices.Guid("cc0ecb2f-552a-4fe4-90f0-227077386890")>]
[<ModuleTool(Name = "Hello.F#", Options = ModuleToolOptions.AllMenus)>]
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
* Command class (prefix *Demo:*)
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
