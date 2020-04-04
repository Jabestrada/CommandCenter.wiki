### Commands in this page

[FileCopyCommand](#FileCopyCommand)

[FileDeleteCommand](#FileDeleteCommand)

[DirectoryDeleteCommand](#DirectoryDeleteCommand)

[DirectoryDeleteContentsOnlyCommand](#DirectoryDeleteContentsOnlyCommand)

[DirectoryCopyContentsCommand](#DirectoryCopyContentsCommand)

[MultiFileRenameWithPatternCommand](#MultiFileRenameWithPatternCommand)

[RenameFilesInDirectoryWithPatternCommand](#RenameFilesInDirectoryWithPatternCommand)

[OpenExplorerCommand](#OpenExplorerCommand)

***

[back to top](#commands-in-this-page)
### FileCopyCommand
Copies one or more source files to their respective targets. Command will fail if target file already exists.

*Undo Behavior*: Will delete copied file<br/>

*Configuration TypeName*: <br/>**CommandCenter.Commands, CommandCenter.Commands.FileSystem.FileCopyCommand**


*ctorArgs*:<br/>
1. backupDir: backup directory to be used internally by the command<br/>
2. source: full path of source file to be copied<br/>
3. target: full path to target destination file<br/>
 
Multiple source-target file pairs can be specified in the config file, as shown below:

*Sample Config Entry*<br/>

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.FileSystem.FileCopyCommand</typeName>
      <shortDescription>Copy .configs from live apps to staging apps</shortDescription>
      <ctorArgs>
        <ctorArg name='backupDir' value='C:\MyTempFolder' />
        <ctorArg name='source1' value='C:\MyLiveAppsFolder\App1\app.config' />
        <ctorArg name='target1' value='C:\MyStagingFolder\App1\app.config' />
        <ctorArg name='source2' value='C:\MyLiveAppsFolder\Web1\web.config' />
        <ctorArg name='target2' value='C:\MyStagingFolder\Web1\web.config' />
      </ctorArgs>
    </command>

Each source entry must be paired with a target entry; otherwise, the framework will raise an exception during Command construction.

[back to top](#commands-in-this-page)

### FileDeleteCommand
Deletes a file.  Command will succeed even if source file does not exist.

*Undo Behavior*: Will restore deleted file if it existed prior to deletion<br/>

*Configuration TypeName*: <br/>**CommandCenter.Commands, CommandCenter.Commands.FileSystem.FileDeleteCommand**

*ctorArgs*:<br/>
1. file: source file to delete<br/>
2. backupDir: backup directory to be used internally by the command<br/>

*Sample Config Entry*<br/>

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.FileSystem.FileDeleteCommand</typeName>
      <shortDescription>Delete old zip package file</shortDescription>
      <ctorArgs>
        <ctorArg name='source' value='C:\MyOldApp.zip' />
        <ctorArg name='backupDir' value='C:\MyTempFolder' />
      </ctorArgs>
    </command>

[back to top](#commands-in-this-page)

### DirectoryDeleteCommand
Deletes a directory and its contents (files and sub-directories) recursively.  Command will succeed even if source directory does not exist.

*Undo Behavior*: Will restore deleted folder and its contents if it existed prior to deletion<br/>

*Configuration TypeName*: <br/>
**CommandCenter.Commands, CommandCenter.Commands.FileSystem.DirectoryDeleteCommand**

*ctorArgs*:<br/>
1. dirToDelete: directory to delete<br/>
2. backupDir: backup directory to be used internally by the command<br/>

*Sample Config Entry*<br/>

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.FileSystem.DirectoryDeleteCommand</typeName>
      <shortDescription>Delete temp directory</shortDescription>
      <ctorArgs>
        <ctorArg name='dirToDelete' value='C:\MyAppsTempDirectory' />
        <ctorArg name='backupDir' value='C:\MyTempFolder' />
      </ctorArgs>
    </command>

[back to top](#commands-in-this-page)

### DirectoryDeleteContentsOnlyCommand
Recursively deletes the contents (files and sub-directories) of one or more directories, leaving the directories themselves intact.

*Undo Behavior*: Will restore the deleted contents that existed prior to deletion<br/>

*Configuration TypeName*:<br/>
**CommandCenter.Commands, CommandCenter.Commands.FileSystem.DirectoryDeleteContentsOnlyCommand**

*ctorArgs*:<br/>
1. backupDir: backup directory to be used internally by the command<br/>
2. dirToDelete: directory to delete contents for<br/>

One can specify multiple directories by adding as many directories to delete, as shown below:

*Sample Config Entry*<br/>

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.FileSystem.DirectoryDeleteContentsOnlyCommand</typeName>
      <shortDescription>Delete files from publish directory</shortDescription>
      <ctorArgs>
        <ctorArg name='backupDir' value='C:\MyTempFolder' />
        <ctorArg name='dirToDelete1' value='C:\MyPublishDirectory1' />
        <ctorArg name='dirToDelete2' value='C:\MyPublishDirectory2' />
      </ctorArgs>
    </command>

[back to top](#commands-in-this-page)

### DirectoryCopyContentsCommand
Copies a directory's contents (files and sub-directories) recursively to a target directory. Command will fail if any of the target files or folders already exist.

*Undo Behavior*: Will delete files and folders that were copied<br/>

*Configuration TypeName*:<br/>
**CommandCenter.Commands, CommandCenter.Commands.FileSystem.DirectoryCopyContentsCommand**

*ctorArgs*:<br/>
1. sourceDirectory: directory to copy contents from<br/>
2. targetDirectory: directory to copy contents to</br>

*Sample Config Entry*<br/>

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.FileSystem.DirectoryCopyContentsCommand</typeName>
      <shortDescription>Copy files from staging to live directory</shortDescription>
      <ctorArgs>
        <ctorArg name='sourceDirectory' value='C:\MyStagingDirectory\App1' />
        <ctorArg name='targetDirectory' value='C:\MyLiveDirectory\App1' />
      </ctorArgs>
    </command>

[back to top](#commands-in-this-page)

### MultiFileRenameWithPatternCommand
Renames one or more files using a naming pattern. Command will fail if any of the source files do not exist.

*Undo Behavior*: Will restore original names of renamed file(s)<br/>

*Configuration TypeName*:<br/>
**CommandCenter.Commands, CommandCenter.Commands.FileSystem.MultiFileRenameWithPatternCommand**

*ctorArgs*:<br/>
1. pattern: naming pattern to use during the rename. The following tokens are supported:
* [n] - filename without the extension
* [e] - filename extension including the dot
* [d:*format*] - date pattern where *format* is the same set of format strings supported by .NET Framework's DateTime.ToString(*format*)<br/>
2. sourceFile: source file to rename; more than one source file can be specified by adding as many sourceFile entries as required as long as the name attribute values are unique, per standard XML rules.<br/><br/>


*Sample Config Entry*<br/>

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.FileSystem.MultiFileRenameWithPatternCommand</typeName>
      <shortDescription>Rename log files</shortDescription>
      <ctorArgs>
        <ctorArg name='pattern' value='prod-logs-[n]-[d:yyyyMMdd]-[d:hhmm][e]' />
        <ctorArg name='sourceFile1' value='C:\Logs\App1\info.log' />
        <ctorArg name='sourceFile2' value='C:\Logs\App2\info.log' />
      </ctorArgs>
    </command>

[back to top](#commands-in-this-page)

### RenameFilesInDirectoryWithPatternCommand
Renames files within one or more directories using a naming pattern. Command will fail if any of the source directories do not exist but will succeed even if none of the source directories contain any files. Command is not recursive, i.e., it won't process files under sub-directories of source folder(s).

*Undo Behavior*: Will restore original names of renamed file(s)<br/>

*Configuration TypeName*:<br/>
**CommandCenter.Commands, CommandCenter.Commands.FileSystem.RenameFilesInDirectoryWithPatternCommand**

*ctorArgs*:<br/>
1. pattern: same pattern supported by MultiFileRenameWithPatternCommand<br/>
2. sourceFolder: source folder containing files to rename; more than one source folder can be specified by adding as many sourceFolder entries as required as long as the name attribute values are unique, per standard XML rules.<br/><br/>


*Sample Config Entry*<br/>

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.FileSystem.RenameFilesInDirectoryWithPatternCommand</typeName>
      <shortDescription>Rename log files</shortDescription>
      <ctorArgs>
        <ctorArg name='pattern' value='prod-logs-[n]-[d:yyyyMMdd]-[d:hhmm][e]' />
        <ctorArg name='sourceFolder1' value='C:\Logs\App1' />
        <ctorArg name='sourceFolder2' value='C:\Logs\App2' />
      </ctorArgs>
    </command>

[back to top](#commands-in-this-page)

### OpenExplorerCommand
Opens one or more specified folders in Windows Explorer.

*Undo Behavior*: Not supported<br/>

*Configuration TypeName*:<br/>
**CommandCenter.Commands, CommandCenter.Commands.FileSystem.OpenExplorerCommand**

*ctorArgs*:<br/>
1. folder: folder to open in Windows Explorer<br/>

One can open multiple windows by specifying as many entries as shown below:

*Sample Config Entry*<br/>

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.FileSystem.OpenExplorerCommand</typeName>
      <shortDescription>Open application directory</shortDescription>
      <ctorArgs>
        <ctorArg name='folder1' value='C:\MyApp1' />
        <ctorArg name='folder2' value='C:\MyApp2' />
      </ctorArgs>
    </command>

[back to top](#commands-in-this-page)