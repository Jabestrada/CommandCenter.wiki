Before you attempt to write your own Command implementation, make sure you've read the [walkthrough](https://github.com/Jabestrada/CommandCenter/blob/master/Documentation/Walkthrough.pdf), and have skimmed through the [Commands Reference](https://github.com/Jabestrada/CommandCenter/wiki/Commands-Reference).

# BaseCommand Basics
If you need to create your own custom command, inheriting from **CommandCenter.Infrastructure.BaseCommand** (located in CommandCenter.Infrastructure assembly) is the direct option. Its intuitive interface needs minimal explanation:
* **void Do()** - should contain the logic of what the command is supposed to accomplish.
* **bool DidCommandSucceed** - determines whether the command succeeded or not. The framework inspects this property to determine the final status of the command. It is the responsibility of the implementer to assign the appropriate value to this property. Since the default value is false, the command is deemed failed unless the implementing code tells otherwise.
* **bool IsUndoable** - determines whether a command is capable of undoing/rolling back its actions; if IsUndoable is set to false, Undo() is not called even when Undo() contains implementation code.
* **void Undo()** - should contain logic that will undo/rollback the actions that were carried out in Do(); IsUndoable should return true for Undo to be called during the undo/rollback sequence.
* **void Cleanup()** - contains any cleanup code required by the command; e.g., the built-in FileDeleteCommand creates a backup of the file to be deleted before the actual deletion takes place. If FileDeleteCommand.Undo() is called, then the backup  copy is restored to its original location. In order to guarantee that the backup file is deleted regardless of FileDeleteCommand's outcome, Cleanup() contains the code to delete the backup file.
* **void HasPreFlightCheck** - determines whether a command implements a pre-flight check where it determines whether it will likely succeed or not if it is run. If HasPreFlightCheck is false, then a command's PreFlightCheck implementation is not called when a pre-flight check is requested.
* **bool PreFlightCheck()** - contains the pre-flight implementation of a command. For instance, the FileCopyCommand fails its pre-flight check if the source file doesn't exist; it doesn't mean it will actually fail when run because a preceding command might be responsible for creating the source file in its expected location. A command's PreFlightCheck is called only if its HasPreFlightCheck property is set to true. To signify success, implementers are encouraged not just to return true but to return the output of the inherited method DefaultPreflightCheckSuccess() for consistency with other commands.
* **bool DidCommandSucceed** - a command signals success or failure by setting the DidCommandSucceed property accordingly. If a command signals failure, succeeding commands in the chain are not run, and commands that had been started will have their Undo() implementations called in FIFO basis.

# BaseCommand Implementation Sample

Below is the implementation of the ConditionalPauseCommand which is a good place to start learning how to create your own commands:

    public class ConditionalPauseCommand : BaseCommand {
        public string[] PromptTexts { get; protected set; }
        public override bool IsUndoable => false;
        public ConditionalPauseCommand(params string[] linesOfText) {
            PromptTexts = linesOfText;
        }

        public override void Do() {
            SendReport($"{ShortName} => User dialog displayed. Awaiting user input...", ReportType.Progress);
            var userReply = MessageBox.Show(string.Join(Environment.NewLine, PromptTexts), "User Input Needed", MessageBoxButtons.YesNo, MessageBoxIcon.Question);
            DidCommandSucceed = userReply == DialogResult.Yes;
            var cmdResult = DidCommandSucceed ? "succeeded" : "failed";
            SendReport($"{ShortName}=> Command {cmdResult} because user responded with {userReply}",
                       DidCommandSucceed ? ReportType.DoneTaskWithSuccess : ReportType.DoneTaskWithFailure);
         }
    }