This page contains a list of the available out-of-the-box commands in this repo, listed by category.

## File System Commands


### FileCopyCommand
Copies a source file to a target directory. Command will fail target file already exists.

Configuration TypeName: 

**CommandCenter.Commands, CommandCenter.Commands.FileSystem.FileCopyCommand**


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


### FileDeleteCommand
Deletes a file.  Command will succeed even if source file does not exist.

Configuration TypeName: 

**CommandCenter.Commands, CommandCenter.Commands.FileSystem.FileDeleteCommand**

ctorArgs:
1. file: source file to delete
2. backupDir: backup directory to be used internally by the command

Sample Config Entry:

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.FileSystem.FileDeleteCommand</typeName>
      <shortDescription>Delete old zip package file</shortDescription>
      <ctorArgs>
        <ctorArg name='source' value='C:\MyOldApp.zip' />
        <ctorArg name='backupDir' value='C:\MyTempFolder' />
      </ctorArgs>
    </command>


### DirectoryDeleteCommand
Deletes a directory and its contents (files and sub-directories) recursively.  Command will succeed even if source directory does not exist.

Configuration TypeName: 

**CommandCenter.Commands, CommandCenter.Commands.FileSystem.DirectoryDeleteCommand**

ctorArgs:
1. dirToDelete: directory to delete
2. backupDir: backup directory to be used internally by the command

Sample Config Entry:

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.FileSystem.DirectoryDeleteCommand</typeName>
      <shortDescription>Delete temp directory</shortDescription>
      <ctorArgs>
        <ctorArg name='dirToDelete' value='C:\MyAppsTempDirectory' />
        <ctorArg name='backupDir' value='C:\MyTempFolder' />
      </ctorArgs>
    </command>


### DirectoryDeleteContentsOnlyCommand
Deletes a directory's contents (files and sub-directories) recursively, leaving the directory itself intact.

Configuration TypeName: 

**CommandCenter.Commands, CommandCenter.Commands.FileSystem.DirectoryDeleteContentsOnlyCommand**

ctorArgs:
1. dirToDelete: directory to delete contents for
2. backupDir: backup directory to be used internally by the command

Sample Config Entry:

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.FileSystem.DirectoryDeleteContentsOnlyCommand</typeName>
      <shortDescription>Delete files from publish directory</shortDescription>
      <ctorArgs>
        <ctorArg name='dirToDelete' value='C:\MyPublishDirectory' />
        <ctorArg name='backupDir' value='C:\MyTempFolder' />
      </ctorArgs>
    </command>

### DirectoryCopyContentsCommand
Copies a directory's contents (files and sub-directories) recursively to a target directory. Command will fail if any of the target files or folders already exist.

Configuration TypeName: 

**CommandCenter.Commands, CommandCenter.Commands.FileSystem.DirectoryCopyContentsCommand**

ctorArgs:
1. sourceDirectory: directory to copy contents from
2. targetDirectory: directory to copy contents to

Sample Config Entry:

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.FileSystem.DirectoryCopyContentsCommand</typeName>
      <shortDescription>Copy files from staging to live directory</shortDescription>
      <ctorArgs>
        <ctorArg name='sourceDirectory' value='C:\MyStagingDirectory\App1' />
        <ctorArg name='targetDirectory' value='C:\MyLiveDirectory\App1' />
      </ctorArgs>
    </command>