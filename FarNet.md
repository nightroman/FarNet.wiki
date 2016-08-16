
FarNet provides the .NET API for Far Manager and the runtime infrastructure for
its modules. The API is exposed in comfortable object oriented way and most of
tedious programming is done internally.

FarNet, as the platform for .NET modules, is installed in the first place.

---

Distributed as the NuGet package [FarNet](https://www.nuget.org/packages/FarNet)

- [How to download and install](https://raw.githubusercontent.com/nightroman/FarNet/master/Install-FarNet.en.txt)
- [Как загрузить и установить](https://raw.githubusercontent.com/nightroman/FarNet/master/Install-FarNet.ru.txt)
- [English forum](http://forum.farmanager.com/viewtopic.php?f=39&t=3884)
- [Russian forum](http://forum.farmanager.com/viewtopic.php?f=5&t=419)

---
### FarNet API

FarNet API exposes Far Manager object model for .NET modules. FarNet modules
are standard .NET assemblies (.dll) with references to:

- *Far Manager\FarNet\FarNet.dll* - required, FarNet API
- *Far Manager\FarNet\FarNet.Tools.dll* - optional, helper tools

FarNet API documentation is included to the package as *FarNetApi.chm*.

---
### Create a module

The steps to perform in order to create a module and see how it works:

- In Visual Studio create a .NET class library project *Hello*.
- Add a reference to *"Far Manager\FarNet\FarNet.dll"*.
- Create the class `Hello` (see examples below).
- Compile the assembly *Hello.dll*.
- Create the module folder *"Far Manager\FarNet\Modules\Hello"*.
- Copy *"Hello.dll"* to the module folder.
- Start (restart) Far Manager.
- Open the plugin menu (`[F11]`), see the item *"Hello"*.
- Select the item, a dialog box with *"Hello!"* is shown.

---
### Sample code

"Hello" in C#, shown as the item "Hello" in Far Manager plugin menus (`[F11]`)

```c#
    using System;
    using FarNet;

    [System.Runtime.InteropServices.Guid("8f7ba3b1-7fe9-4912-9f30-b2f43ef47310")]
    [ModuleTool(Name = "Hello", Options = ModuleToolOptions.AllMenus)]
    public class Hello : ModuleTool
    {
        public override void Invoke(object sender, ModuleToolEventArgs e)
        {
            Far.Api.Message("Hello!");
        }
    }
```

The same in F#

```FSharp
    module Test
    open FarNet

    [<System.Runtime.InteropServices.Guid("c70150d8-42ea-402a-be06-6ff85555fa33")>]
    [<ModuleTool(Name = "Hello", Options = ModuleToolOptions.AllMenus)>]
    type FSharpTool() =
        inherit ModuleTool()
        override this.Invoke(sender, e) =
            Far.Api.Message("Hello!")
```

---
### More samples

The source code is included to the FarNet package.

[Backslash](https://github.com/nightroman/FarNet/tree/master/Modules/Backslash)

* Escapes and unescapes \ and " in editor selection with \

[EditorKit](https://github.com/nightroman/FarNet/tree/master/Modules/EditorKit)

* Trims line ends on saving a file
* Sets tabs expansion mode to *All* for some files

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

[TryPanelFSharp](https://github.com/nightroman/FarNet/tree/master/Modules/TryPanelFSharp)

* The same module as above but written in F#.

---
