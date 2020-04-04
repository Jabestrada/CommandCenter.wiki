### Commands in this page

[IisAppPoolStartCommand](#IisAppPoolStartCommand)

[IisAppPoolStopCommand](#IisAppPoolStopCommand)


***

### IisAppPoolStartCommand
Starts an IIS application pool

*Undo Behavior*: Will stop target application pool<br/>

*Configuration TypeName*:<br/>
**CommandCenter.Commands, CommandCenter.Commands.IIS.IisAppPoolStartCommand**

*ctorArgs*:<br/>
1. exe: local path to appcmd.exe<br/>
2. appPoolName: name of IIS application pool to start<br/>

*Sample Config Entry*<br/>

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.IIS.IisAppPoolStartCommand</typeName>
      <shortDescription>Start app pool</shortDescription>
      <ctorArgs>
        <ctorArg name='exe' value='C:\Windows\System32\inetsrv\appcmd.exe' />
        <ctorArg name='appPoolName' value='MyAppPool' />
      </ctorArgs>
    </command>
[back to top](#commands-in-this-page)
### IisAppPoolStopCommand
Stops an IIS application pool

*Undo Behavior*: Will start target application pool if it was running prior to stop command<br/>

*Configuration TypeName*:<br/>
**CommandCenter.Commands, CommandCenter.Commands.IIS.IisAppPoolStopCommand**

*ctorArgs*:<br/>
1. exe: local path to appcmd.exe<br/>
2. appPoolName: name of IIS application pool to stop<br/>

*Sample Config Entry*<br/>

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.IIS.IisAppPoolStopCommand</typeName>
      <shortDescription>Stop app pool</shortDescription>
      <ctorArgs>
        <ctorArg name='exe' value='C:\Windows\System32\inetsrv\appcmd.exe' />
        <ctorArg name='appPoolName' value='MyAppPool' />
      </ctorArgs>
    </command>

[back to top](#commands-in-this-page)