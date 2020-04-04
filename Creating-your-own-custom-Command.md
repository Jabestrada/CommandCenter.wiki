Before you attempt to write your own Command implementation, make sure you've read the [walkthrough](https://github.com/Jabestrada/CommandCenter/blob/master/Documentation/Walkthrough.pdf), and have skimmed through the [Commands Reference](https://github.com/Jabestrada/CommandCenter/wiki/Commands-Reference).

# BaseCommand Basics
If you need to create your own custom command, inheriting from **CommandCenter.Infrastructure.BaseCommand** (located in **CommandCenter.Infrastructure.dll** assembly) is the direct option. Its intuitive interface needs minimal explanation:
* **void Do()** - should contain the logic of what the command is supposed to accomplish.
* **bool DidCommandSucceed** - determines whether the command succeeded or not. The framework inspects this property to determine the final status of the command. It is the responsibility of the implementer to assign the appropriate value to this property. Since the default value is false, the command is deemed failed unless the implementing code tells otherwise.
* **bool IsUndoable** - determines whether a command is capable of undoing/rolling back its actions; if IsUndoable is set to false, Undo() is not called even when Undo() contains implementation code.
* **void Undo()** - should contain logic that will undo/rollback the actions that were carried out in Do(); IsUndoable should return true for Undo to be called during the undo/rollback sequence.
* **void Cleanup()** - contains any cleanup code required by the command; e.g., the built-in FileDeleteCommand creates a backup of the file to be deleted before the actual deletion takes place. If FileDeleteCommand.Undo() is called, then the backup  copy is restored to its original location. In order to guarantee that the backup file is deleted regardless of FileDeleteCommand's outcome, Cleanup() contains the code to delete the backup file.
* **void HasPreFlightCheck** - determines whether a command implements a pre-flight check where it determines whether it will likely succeed or not if it is run. If HasPreFlightCheck is false, then a command's PreFlightCheck implementation is not called when a pre-flight check is requested.
* **bool PreFlightCheck()** - contains the pre-flight implementation of a command. For instance, the FileCopyCommand fails its pre-flight check if the source file doesn't exist; it doesn't mean it will actually fail when run because a preceding command might be responsible for creating the source file in its expected location. A command's PreFlightCheck is called only if its HasPreFlightCheck property is set to true. To signify success, implementers are encouraged not just to return true but to return the output of the inherited method DefaultPreflightCheckSuccess() for consistency with other commands.
* **bool DidCommandSucceed** - a command signals success or failure by setting the DidCommandSucceed property accordingly. If a command signals failure, succeeding commands in the chain are not run, and commands that had been started will have their Undo() implementations called in FIFO basis.

# Simple BaseCommand Implementation

Below is the implementation of one of the simplest commands ConditionalPauseCommand, which is a good place to start learning how to create custom commands:
    
    // Add reference to assembly CommandCenter.Infrastructure.dll

    using CommandCenter.Infrastructure;
    using CommandCenter.Infrastructure.Orchestration;
    using System;
    using System.Windows.Forms;
    
    public class ConditionalPauseCommand : BaseCommand {
        public string[] PromptTexts { get; protected set; }
        public override bool IsUndoable => false;
        public ConditionalPauseCommand(params string[] linesOfText) {
            PromptTexts = linesOfText;
        }

        public override void Do() {
            SendReport($"User dialog displayed. Awaiting user input...", ReportType.Progress);
            var userReply = MessageBox.Show(string.Join(Environment.NewLine, PromptTexts), "User Input Needed", MessageBoxButtons.YesNo, MessageBoxIcon.Question);
            DidCommandSucceed = userReply == DialogResult.Yes;
            var cmdResult = DidCommandSucceed ? "succeeded" : "failed";
            SendReport($"Command {cmdResult} because user responded with {userReply}",
                       DidCommandSucceed ? ReportType.DoneTaskWithSuccess : ReportType.DoneTaskWithFailure);
         }
    }

## Key Points
**1.  Constructor parameters** - ConditionalPauseCommand's constructor takes a variable number of parameters (params string[] linesOfText) which represent the lines of text that will be displayed to the user. The actual constructor values will be taken from the config file during Commands instantiation by the framework via Reflection:

    <command>
      <typeName>CommandCenter.Commands,  CommandCenter.Commands.WinForms.ConditionalPauseCommand</typeName>
        <shortDescription>Conditional pause 1</shortDescription>
        <ctorArgs>
          <ctorArg name='line1' value='Please confirm that Web Server 1 is out of the load balancer.'/>
          <ctorArg name='line2' value='Continue?' />
      </ctorArgs>
    </command>

**2. Undo** - Since ConditionalPauseCommand does not have any permanent side effects on its host computer, it doesn't implement Undo and thus returns false in IsUndoable.

**3. Preflight** - ConditionalPauseCommand does not have external dependencies that needs to be checked, so it omitted implementing Preflight, which is off by default.

**4. DidCommandSucceed** - ConditionalPauseCommand signals success by setting DidCommandSucceed to true if the user clicks on the Yes button during run-time. It's important to set DidCommandSucceed because it defaults to false, and the command execution chain will terminate when it encounters the first command to not succeed.

**5. Status reporting** - ConditionalPauseCommand sends status reports to the framework using the inherited method SendReport. SendReport has a number of overloads but in its simplest form, it takes a message (type String) and a message type (enum type ReportType), which has the following values: 
* Progress
* DoneTaskWithSuccess 
* DoneTaskWithFailure
* UndoneTaskWithSuccess
* UndoneTaskWithFailure
* DoneCleanupWithSuccess
* DoneCleanupWithFailure
* DonePreflightWithSuccess
* DonePreFlightWithFailure

Use the appropriate ReportType depending on the state of your custom command when the report was sent. The framework uses the sent reports for accurate end-user notification during run-time, but you can also use the reporting framework to verify your unit tests by subscribing to the OnReportSent event of the command. Below is an actual unit test that illustrates this:

[FileDeleteCommand.Tests.cs](https://github.com/Jabestrada/CommandCenter/blob/master/CommandCenter.Tests/CommandCenter.Commands.Tests/FileDeleteCommand.Tests.cs)

    [TestMethod]
    public void itShouldFailIfDeleteFails() {
            var fileSysCommand = new MockFileSystemCommand();
            var fakeFileSystem = new FakeFileSystem(fileSysCommand);
            fileSysCommand.FileDeleteFunc = (filename) => {
                throw new ApplicationException("Exception raised by MockFileSystemCommand during FileDelete");
            };
            var source = @"c:\dummysourcefile.txt";
            fakeFileSystem.AddFiles(source);
            var fileDeleteCommand = new FileDeleteCommand(@"c:\dummybackupdir", fileSysCommand, source);
            var reports = new List<CommandReport>();
            fileDeleteCommand.OnReportSent += (command, args) => {
                reports.Add(new CommandReport {
                    Reporter = command,
                    Message = args.Message,
                    ReportType = args.ReportType
                });
            };

            fileDeleteCommand.Do();
            Assert.IsFalse(fileDeleteCommand.DidCommandSucceed);
            Assert.IsTrue(reports.Any(r => r.ReportType == ReportType.DoneTaskWithFailure &&
                                           r.Reporter.Id == fileDeleteCommand.Id));
    }


# Full BaseCommand Pseudo-Implementation
Below is the pseudo-code of a hypothetical command named SeedDatabaseCommand, which implements the full interface exposed by BaseCommand (Do, Undo, Cleanup and PreFlightCheck):

    using CommandCenter.Infrastructure;
    using CommandCenter.Infrastructure.Orchestration;
    using System;

    namespace CommandCenter.Commands {
        public class SeedDatabaseCommand : BaseCommand {
           private readonly string _connString;
           private readonly string _databaseName;

           public override bool IsUndoable => true;
           public override bool HasPreFlightCheck => true;

           public SeedDatabaseCommand(string connectionString) {
               _connString = connectionString;
               _databaseName = parseDatabaseName(connectionString);
           }

           public override void Do() {
              try {
                SendReport($"Opening database {_databaseName} ...", ReportType.Progress);
                openDatabase();
                SendReport($"Backing up database {_databaseName} ...", ReportType.Progress);
                backupDatabase();
                SendReport($"Seeding database {_databaseName} ...", ReportType.Progress);
                seedDatabase();
                SendReport($"Database-seeding of {_databaseName} successful", ReportType.DoneTaskWithSuccess);
                DidCommandSucceed = true;
              }
              catch (Exception exc) {
                SendReport($"Database-seeding of {_databaseName} FAILED: {exc.Message}", ReportType.DoneTaskWithFailure);
                DidCommandSucceed = false;
              }
            }

            public override bool PreFlightCheck() {
               try {
                 SendReport($"Checking database connection to {_databaseName} ...", ReportType.Progress);
                 checkDbConnection();
                 SendReport($"Successfully connected to {_databaseName}", ReportType.DonePreflightWithSuccess);
                 return true;
               }
               catch (Exception exc) {
                 SendReport($"Failed to connect to {_databaseName}: {exc.Message}", ReportType.DonePreFlightWithFailure);
                 return false;
               }
             }

             public override void Undo() {
                try {
                  SendReport($"Undoing by restoring backup of {_databaseName} ...", ReportType.Progress);
                  restoreDatabaseFromBackup();
                  SendReport($"Successfully restored backup of {_databaseName}", ReportType.UndoneTaskWithSuccess);
                }
                catch (Exception exc) {
                   SendReport($"Failed to restore backup of {_databaseName}: {exc.Message}", ReportType.UndoneTaskWithFailure);
                }
              }

              public override void Cleanup() {
                 try {
                   SendReport($"Cleaning up by deleting backup of {_databaseName} ...", ReportType.Progress);
                   deleteOrArchiveOrWhateverDatabaseBackup();
                   SendReport($"Successfully deleted backup of {_databaseName}", ReportType.DoneCleanupWithSuccess);
                 }
                 catch (Exception exc) {
                   SendReport($"Failed to delete backup of {_databaseName}: {exc.Message}", ReportType.DoneCleanupWithFailure);
                 }
              }
       }
    }
