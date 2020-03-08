This page contains a list of the available out-of-the-box commands in this repo, listed by category.

## File System Commands


### FileCopyCommand
Copies a source file to a target directory. Command will fail if target file already exists.

*Undo Behavior*: Will delete copied file<br/>

*Configuration TypeName*: <br/>**CommandCenter.Commands, CommandCenter.Commands.FileSystem.FileCopyCommand**


*ctorArgs*:<br/>
1. source: full path of source file to be copied<br/>
2. target: destination directory to which source file will be copied<br/>
3. backupDir: backup directory to be used internally by the command<br/>

*Sample Config Entry*<br/>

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


### DirectoryDeleteContentsOnlyCommand
Deletes a directory's contents (files and sub-directories) recursively, leaving the directory itself intact.

*Undo Behavior*: Will restore folder's deleted contents that existed prior to deletion<br/>

*Configuration TypeName*:<br/>
**CommandCenter.Commands, CommandCenter.Commands.FileSystem.DirectoryDeleteContentsOnlyCommand**

*ctorArgs*:<br/>
1. dirToDelete: directory to delete contents for<br/>
2. backupDir: backup directory to be used internally by the command<br/>

*Sample Config Entry*<br/>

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

### OpenExplorerCommand
Opens specified folder in Windows Explorer.

*Undo Behavior*: Not supported<br/>

*Configuration TypeName*:<br/>
**CommandCenter.Commands, CommandCenter.Commands.FileSystem.OpenExplorerCommand**

*ctorArgs*:<br/>
1. folder: folder to open in Windows Explorer<br/>

*Sample Config Entry*<br/>

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.FileSystem.OpenExplorerCommand</typeName>
      <shortDescription>Open application directory</shortDescription>
      <ctorArgs>
        <ctorArg name='folder' value='C:\MyApps' />
      </ctorArgs>
    </command>

## IIS-related Commands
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

## MSBuild-related Commands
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