### GitCloneCommand
Runs `git clone` on a specified branch of a git repository

*Undo Behavior*: Not supported<br/>

*Configuration TypeName*:<br/>
**CommandCenter.Commands, CommandCenter.Commands.Git.GitCloneCommand**

*ctorArgs*:<br/>
1. exe: local path to git.exe<br/>
2. remote: URI to remote Git repository<br/>
3. branch: git branch to clone
4. cloneTo: Local path to target directory to clone to; command will fail if target directory is not empty

*Sample Config Entry*<br/>

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.Git.GitCloneCommand</typeName>
      <shortDescription>Clone web app repo</shortDescription>
      <ctorArgs>
        <ctorArg name='exe' value='C:\Program Files\Git\bin\git.exe' />
        <ctorArg name='remote' value='https://github.com/myGitAccount/MyGitApp' />
        <ctorArg name='branch' value='master' />
        <ctorArg name='cloneTo' value='C:\MyApps\MyGitApp' />
      </ctorArgs>
    </command>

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