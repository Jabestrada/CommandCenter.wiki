### Commands in this page

[MsCleanRebuildCommand](#MsCleanRebuildCommand)

[MsPublishWebAppCommand](#MsPublishWebAppCommand)


***

### MsCleanRebuildCommand
Cleans and rebuilds a target solution using specified build configuration

*Undo Behavior*: Not supported<br/>

*Configuration TypeName*:<br/>
**CommandCenter.Commands, CommandCenter.Commands.MsBuild.MsCleanRebuildCommand**

*ctorArgs*:<br/>
1. exe: local path to MsBuild.exe<br/>
2. solution: path to .sln file<br/>
3. configuration: build configuration to use (Release, Debug, etc.) <br/>

*Sample Config Entry*<br/>

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.MsBuild.MsCleanRebuildCommand</typeName>
      <shortDescription>Rebuild solution</shortDescription>
      <ctorArgs>
        <ctorArg name='exe' value='C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\MSBuild\Current\Bin\MsBuild.exe' />
        <ctorArg name='solution' value='C:\MyProjects\App1\App1.sln' />
        <ctorArg name='configuration' value='Release' />
      </ctorArgs>
    </command>
[back to top](#commands-in-this-page)
### MsPublishWebAppCommand
Publishes a web project using a specified build configuration and publishing profile. Under the hood, target web project is cleaned and rebuilt prior to publish.

*Undo Behavior*: Not supported<br/>

*Configuration TypeName*:<br/>
**CommandCenter.Commands, CommandCenter.Commands.MsBuild.MsPublishWebAppCommand**

*ctorArgs*:<br/>
1. exe: local path to MsBuild.exe<br/>
2. project: path to web app .csproj/.vbproj file<br/>
3. configuration: build configuration to use (Release, Debug, etc.) <br/>
4. publishProfile: name of publishing profile to use

*Sample Config Entry*<br/>

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.MsBuild.MsPublishWebAppCommand</typeName>
      <shortDescription>Publish my web app</shortDescription>
      <ctorArgs>
        <ctorArg name='exe' value='C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\MSBuild\Current\Bin\MsBuild.exe' />
        <ctorArg name='project' value='C:\MyProjects\App1\MyWebService\MyWebService.csproj' />
        <ctorArg name='configuration' value='Release' />
        <ctorArg name='publishProfile' value='FolderProfile.xml' />
      </ctorArgs>
    </command>

[back to top](#commands-in-this-page)