### Zip7CompressCommand
Compresses files and folders using `7z.exe`. Command will fail if target file exists.

*Undo Behavior*: Will delete zipped file<br/>

*Configuration TypeName*:<br/>a
**CommandCenter.Commands, CommandCenter.Commands.FileZip.Zip7CompressCommand**

*ctorArgs*:<br/>
1. exe: local path to 7z.exe<br/>
2. targetZip: target zip filename<br/>
3. source: file or folder to zip; more than one source file and/or folder can be specified by adding as many source entries as required as long as the name attribute values are unique, per standard XML rules.


*Sample Config Entry*<br/>

    <command>
      <typeName>CommandCenter.Commands, CommandCenter.Commands.FileZip.Zip7CompressCommand</typeName>
      <shortDescription>Zip log files</shortDescription>
      <ctorArgs>
        <ctorArg name='exe' value='C:\Program Files\7-Zip\7z.exe' />
        <ctorArg name='targetZip' value='C:\MyBackups\Logs.7z' />
        <ctorArg name='source1' value='C:\Logs\App1' />
        <ctorArg name='source2' value='C:\Logs\App2' />
      </ctorArgs>
    </command>