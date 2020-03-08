The following are the available out-of-the-box commands in this repo, listed by category.

[File System Commands](https://github.com/Jabestrada/CommandCenter/wiki/File-System-Commands)

[IIS-related Commands](https://github.com/Jabestrada/CommandCenter/wiki/IIS-related-Commands)

[MSBuild-related Commands](https://github.com/Jabestrada/CommandCenter/wiki/MSBuild-related-Commands)


## SVN-related Commands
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

## Git-related Commands
### GitPullCommand
Runs `git pull` on a specified branch of a git repository

*Undo Behavior*: Not supported<br/>

*Configuration TypeName*:<br/>
**CommandCenter.Commands, CommandCenter.Commands.Git.GitPullCommand**

*ctorArgs*:<br/>
1. exe: local path to git.exe<br/>
2. directoryToUpdate: path of local directory to update<br/>
3. remote: local name reference to remote repo
4. branch: branch to update

*Sample Config Entry*<br/>

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.Git.GitPullCommand</typeName>
      <shortDescription>Update web app repo</shortDescription>
      <ctorArgs>
        <ctorArg name='exe' value='C:\Program Files\Git\bin\git.exe' />
        <ctorArg name='directoryToUpdate' value='C:\MyApps\App1' />
        <ctorArg name='remote' value='origin' />
        <ctorArg name='branch' value='master' />
      </ctorArgs>
    </command>

## User Interaction-related Commands
### ConditionalPauseCommand
Displays a message box to the user with Yes and No buttons, and customizable lines of text via configuration. Command execution is suspended until the user makes a choice. If user selects Yes, then execution continues to the next command in the chain; otherwise, command is deemed failed and will trigger the Undo sequence. This can be useful in scenarios where manual intervention is required mid-way into the command chain.

*Undo Behavior*: Not supported<br/>

*Configuration TypeName*:<br/>
**CommandCenter.Commands, CommandCenter.Commands.WinForms.ConditionalPauseCommand**

*ctorArgs*:<br/>
1. line: line of text to display to the user; more than one line can be specified by adding as many line entries as required as long as the name attribute values are unique, per standard XML rules<br/>


*Sample Config Entry*<br/>

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.WinForms.ConditionalPauseCommand</typeName>
      <shortDescription>Check that web node 1 is off the load-balancer</shortDescription>
      <ctorArgs>
        <ctorArg name='line1' value='Web Node 1 is ready for deployment' />
        <ctorArg name='line2' value='Please confirm that there are no more active requests on Web Node 1' />
      </ctorArgs>
    </command>