Welcome to the CommandCenter wiki!

Walkthrough #1: In this walkthrough, we're going to build a command configuration file that will do the following:
1. Update a web app with the latest versions from an SVN repo.
2. Rebuild the updated web app.
3. Publish the web app.
4. Zip the web app.


Step 1: Create XML file "PackageApp.config" with the following initial contents:

`<?xml version="1.0" encoding="utf-8" ?>`
`<commandCenter>`
   `<commands>`
   `</commands>`
`</commandCenter>`

Step 2: Within the <commands> node in PackageApp.config, add the following entry to represent the svn update command:

`<?xml version="1.0" encoding="utf-8" ?>`
`<commandCenter>`
   `<commands>`
    `<command>`
          `<typeName>CommandCenter.Commands, CommandCenter.Commands.Svn.SvnUpdateCommand</typeName>`
          `<shortDescription>Update staging folder with latest source code versions</shortDescription>`
          `<ctorArgs>`
           `<ctorArg name='svnExe' value='C:\Program Files\TortoiseSVN\bin\svn.exe' />`
            `<ctorArg name='directoryToUpdate' value='C:\FullLocalPathToRepo' />`
          `</ctorArgs>`
        `</command>`
    `</commands>`
`</commandCenter>`