
Prerequisites

- Microsoft Visual Studio 2017+ with C++ tools installed.
- Far Manager in *C:\Bin\Far\x64* or *C:\Bin\Far\Win32*.
- [Invoke-Build](https://github.com/nightroman/Invoke-Build) for build automation.

Clone the FarNet repository and change to its directory.

Generate meta files once before building in Visual Studio:

    Invoke-Build Meta

Open *FarNetAccord.sln* in Visual Studio. After opening set *FarNetMan* as the
startup project. Choose the configuration *Debug* or *Release* and the platform
*x64* or *Win32*.

Now you can build the solution. There may be a known issue. On some machines
you can get an error

> ... Cannot open include file: 'stdint.h' ...\PluginSDK\Headers.c\plugin.hpp...

If this is the case then search for *stdint.h* in all installed Visual Studio
and SDK directories. Try to set found directories as the environment variable
*FarNetInclude1* (used before standard includes) or *FarNetInclude2* (used
after standard includes).

This is very annoying but a better workaround is not known.
Some examples on different machines:

- *FarNetInclude1* is set to *C:\Program Files (x86)\Microsoft SDKs\Windows\v7.1A\Include*
- *FarNetInclude2* is set to *C:\Program Files\Microsoft Visual Studio 10.0\VC\include*

In other words, some version of this file is needed for compiling successfully.

The built plugin, FarNet assemblies, and other files are automatically copied
to *C:\Bin\Far\x64* or *C:\Bin\Far\Win32* depending on the current platform.

If you build by Visual Studio then the *TargetFrameworkVersion* is *v4.5*.
Other versions, e.g. *v4.0* and *v3.5*, are built by *Invoke-Build* as:

    Invoke-Build Build -TargetFrameworkVersion v3.5

For such builds you must have Visual Studio 2010 or 2008 because *FarNetMan* is
a C++/CLI project and it requires older tools in order to build it for .NET
v4.0 or v3.5.
