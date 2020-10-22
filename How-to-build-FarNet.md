
**Prerequisites**

- Microsoft Visual Studio 2019 with C++ tools installed.
- Far Manager in *C:\Bin\Far\x64* or *C:\Bin\Far\Win32*.
- [Invoke-Build](https://github.com/nightroman/Invoke-Build) for build automation.

Clone the FarNet repository and change to its directory.

Generate meta files once before building in Visual Studio:

    Invoke-Build Meta

Open *FarNetAccord.sln* in Visual Studio. After opening set *FarNetMan* as the
startup project. Choose the configuration *Debug* or *Release* and the platform
*x64* or *Win32*.

Build the solution.

The result plugin, FarNet assemblies, and other files are automatically copied
to `C:\Bin\Far\x64` or `C:\Bin\Far\Win32` depending on the platform.

If you build by Visual Studio then the *TargetFrameworkVersion* is *v4.5*.
Other versions, e.g. *v3.5* or *v4.0*, are built by *Invoke-Build* as:

    Invoke-Build Build -TargetFrameworkVersion v3.5

For such builds you must have Visual Studio 2008 or 2010 because *FarNetMan*
requires older C++/CLI tools for these frameworks.
