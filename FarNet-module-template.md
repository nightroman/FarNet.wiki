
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
