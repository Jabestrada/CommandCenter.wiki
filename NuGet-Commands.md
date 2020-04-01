### NuGetRestoreCommand
Runs `nuget restore` on a specified target .sln or .csproj file; other targets may be supported that I am not aware of. Please consult nuget.exe documentation for more details.

*Undo Behavior*: Not supported<br/>

*Configuration TypeName*:<br/>
**CommandCenter.Commands, CommandCenter.Commands.NuGet.NuGetRestoreCommand**

*ctorArgs*:<br/>
1. exe: local path to nuget.exe<br/>
2. target: path of Visual Studio solution (.sln) or project file (.csproj or .vbproj)<br/>

*Sample Config Entry*<br/>

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.NuGet.NuGetRestoreCommand</typeName>
      <shortDescription>Restore NuGet packages of solution</shortDescription>
      <ctorArgs>
        <ctorArg name='exe' value='C:\Downloads\nuget.exe' />
        <ctorArg name='target' value='C:\MyProjects\MyWebApp\MyWebApp.sln' />
      </ctorArgs>
    </command>