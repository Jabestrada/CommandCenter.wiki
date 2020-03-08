This page contains a list of the available out-of-the-box commands in this repo, listed by category.

## File System Commands
***
### FileCopyCommand
Copies a source file to a target directory
Configuration TypeName: CommandCenter.Commands, CommandCenter.Commands.FileSystem.FileCopyCommand

ctorArgs:
1. source: full path of source file to be copied
2. target: destination directory to which source file will be copied
3. backupDir: backup directory to be used internally by the command

Sample Config Entry:

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.FileSystem.FileCopyCommand</typeName>
      <shortDescription>Copy .configs from live apps to staging apps</shortDescription>
      <ctorArgs>
        <ctorArg name='source' value='C:\MyLiveAppsFolder\App1\app.config' />
        <ctorArg name='target' value='C:\MyStagingFolder\App1\app.config' />
        <ctorArg name='backupDir' value='C:\MyTempFolder' />
      </ctorArgs>
    </command>

