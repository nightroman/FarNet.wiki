
[.NET SDK]: https://aka.ms/dotnet/download

FarNet provides the .NET API for Far Manager and the runtime infrastructure for
its modules. The API is exposed in comfortable object oriented way and most of
tedious programming is done internally.

FarNet, as the platform for .NET modules, is installed in the first place.

How to install and update FarNet and modules\
https://github.com/nightroman/FarNet#readme

***
### FarNet modules and scripts

FarNet modules and scripts are .NET assemblies using the FarNet API (`%FARHOME%\FarNet\FarNet.dll`).

FarNet API documentation is included as `FarNetApi.chm`.

***
### Create projects from FarNet.template

With [.NET SDK] installed with Visual Studio or manually, the easiest way
to create module and script projects is using `FarNet.template` from the NuGet gallery.
See [FarNet.template](https://github.com/nightroman/FarNet.template#readme) for the instructions.

With templates you avoid several manual steps described next.

***
### Create a module manually

The steps to create and use a simple module:

- In Visual Studio create a .NET class library project `Hello`.
- Add a reference to `%FARHOME%\FarNet\FarNet.dll`.
- Create the class `Hello` (see examples below).
- Build and produce the assembly `Hello.dll`.
- Create the module folder `%FARHOME%\FarNet\Modules\Hello`.
- Copy `Hello.dll` to the module folder.
- Start or restart Far Manager.
- Open the plugin menu (`F11`), see the item `Hello...`.
- Select the item, it shows a dialog box with `Hello...`.

***
### Simple and ALC modules

**Simple modules**

The above manual steps create a simple module. It is usually one assembly with
no extra dependencies. The module folder should not contain `{name}.deps.json`.

Such modules are loaded by `Assembly.LoadFrom` with simple assembly resolution.

Simple modules with extra dependencies often work fine, too. But the assembly
resolver may choose an assembly from another module. This may or may not work
well depending on assembly versions.

Do not include the generated `{name}.deps.json` to the module.
You may stop generating it by setting this project property:

```xml
  <PropertyGroup>
    <GenerateDependencyFile>false</GenerateDependencyFile>
  </PropertyGroup>
```

You may set `OutDir` to the module folder to create the assembly in place:

```xml
  <PropertyGroup>
    <OutDir>$(FarHome)\FarNet\Modules\$(AssemblyName)</OutDir>
    <GenerateDependencyFile>false</GenerateDependencyFile>
  </PropertyGroup>
```

**ALC modules**

These modules are loaded by `AssemblyLoadContext` if `{name}.deps.json` exists.
This way provides better isolation and dependencies are resolved by the deps file.

How to configure the project and assemble the module:

(1) Ensure the generated `{name}.deps.json` is in the module folder.

(2) Check dependencies: nuget / assemblies, private (included) or not.

(3) Configure the project to include dependencies or publish it.
Two possible alternatives:

(3.1) Set `OutDir` to the module folder and set `CopyLocalLockFileAssemblies`
to true in order to copy dependencies to the output:

```xml
  <PropertyGroup>
    <OutDir>$(FarHome)\FarNet\Modules\$(AssemblyName)</OutDir>
    <CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>
  </PropertyGroup>
```

(3.2) Use the build event to publish results and dependencies to the module folder:

```xml
  <Target Name="PostBuild" AfterTargets="PostBuildEvent">
    <Exec Command="dotnet publish -c $(Configuration) -o $(FarHome)\FarNet\Modules\$(AssemblyName) --no-build" />
  </Target>
```

In F# projects, when `FarNet.FSharpFar` is installed (recommended for F#), set
`DisableImplicitFSharpCoreReference` to true and use the private reference to
`FSharp.Core.dll` to avoid duplicates.

***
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
type FSharpTool() =
    inherit ModuleTool()
    override _.Invoke(_, e) =
        Far.Api.Message "Hello from F# module!"
```

***
### FarNet scripts

FarNet scripts are usual assemblies with some methods designed as `fn:` commands.
See [README](https://github.com/nightroman/FarNet/tree/main/FarNet#readme) for details.

Script assemblies are always loaded by `AssemblyLoadContext` with an option to
be unloaded after the call.

Sample scripts:

- [C# sample](https://github.com/nightroman/FarNet/tree/main/Modules/Script)
- [F# sample](https://github.com/nightroman/FarNet/tree/main/Modules/ScriptFS)

***
### Module samples

[Backslash](https://github.com/nightroman/FarNet/tree/main/Modules/Backslash)

* Escapes and unescapes \ and " in editor selection

[EditorKit](https://github.com/nightroman/FarNet/tree/main/EditorKit)

* Supports `.editorconfig` files
* Trims line ends on saving a file
* Sets tabs expansion mode and indentation size

[FarNet.Demo](https://github.com/nightroman/FarNet/tree/main/Modules/FarNet.Demo)

* Host class (not pre-loaded)
* Menu tool class (all areas)
* Command class (prefix `demo:`)
* Explorer class (.resources panel)
* Settings classes (various settings)
* Module help files (.hlf, English and Russian)
* Localized module resources (English and Russian)

[TryPanelCSharp](https://github.com/nightroman/FarNet/tree/main/Modules/TryPanelCSharp)

* Explorer creating and deleting virtual files
* Related panel with some user interaction
* Plugin menu item which opens the panel

[TryPanelFSharp](https://github.com/nightroman/FarNet/tree/main/FSharpFar/samples/TryPanelFSharp)

* The same module as above but written in F#
* With FSharpFar this code may be run as a script

[IronPythonFar](https://github.com/nightroman/FarNet/tree/main/Modules/IronPythonFar)

* Scripting in Python using IronPython 3
* It is simple but may be useful for Python developers
