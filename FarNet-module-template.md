
[.NET SDK]: https://www.microsoft.com/net/learn/get-started/windows

With [.NET SDK] installed with Visual Studio 2017 or manually, the easiest way
to create module projects is using *FarNet.template* from the NuGet gallery.

Note that projects created from the template can be used for development and
debugging in VSCode as well as in Visual Studio.

To install the FarNet module template from the NuGet gallery, run:

```
dotnet new -i FarNet.template
```

Take a look at all templates:

```
dotnet new -l
```

The list should contain "FarNet module":

```
Templates                                         Short Name       Language          Tags
--------------------------------------------------------------------------------------------------------
Console Application                               console          [C#], F#, VB      Common/Console
Class library                                     classlib         [C#], F#, VB      Common/Library
FarNet module                                     farnet           [C#], F#          FarNet/Module
...
```

Then you can create projects using the installed template.

To create a C# (default) or F# module project, in an empty directory with the module name run:

```
dotnet new farnet
dotnet new farnet -lang F#
```

After creating a project take a look at its README.

To uninstall the template, run:

```
dotnet new -u FarNet.template
```
