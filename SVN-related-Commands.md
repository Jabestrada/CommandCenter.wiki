### SvnUpdateCommand
Runs `svn update` on a specified repo

*Undo Behavior*: Not supported<br/>

*Configuration TypeName*:<br/>
**CommandCenter.Commands, CommandCenter.Commands.Svn.SvnUpdateCommand**

*ctorArgs*:<br/>
1. exe: local path to svn.exe<br/>
2. directoryToUpdate: path of local directory to update<br/>

*Sample Config Entry*<br/>

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.Svn.SvnUpdateCommand</typeName>
      <shortDescription>Update web app repo</shortDescription>
      <ctorArgs>
        <ctorArg name='exe' value='C:\Program Files\TortoiseSVN\bin\svn.exe' />
        <ctorArg name='directoryToUpdate' value='C:\MyApps\App1' />
      </ctorArgs>
    </command>