# BaseCommand
If you need to create your own custom command, inheriting from **CommandCenter.Infrastructure.BaseCommand** (located in CommandCenter.Infrastructure assembly) is one of the options. Its intuitive interface needs little explanation:
* **void Do()** - should contain the logic of what the command is supposed to do.
* **bool DidCommandSucceed** - determines whether the command succeeded or not. The framework inspects this property to determine the final status of the command. It is the responsibility of the implementer to assign the appropriate value to this property. Since the default value is false, the command is deemed failed unless the implementing code tells otherwise.
* **bool IsUndoable** - determines whether a command is capable of undoing/rolling back its actions; if IsUndoable is set to false, Undo() is not called even when Undo() contains implementation code.
* **void Undo()** - should contain logic that will undo/rollback the actions that were carried out in Do(); IsUndoable should return true for Undo to be called during the undo/rollback sequence.
* **void Cleanup()** - contains any cleanup code required by the command; e.g., the built-in FileDeleteCommand creates a backup of the file to be deleted before the actual deletion takes place. If FileDeleteCommand.Undo() is called, then the backup  copy is restored to its original location. In order to guarantee that the backup file is deleted regardless of FileDeleteCommand's outcome, Cleanup() contains the code to delete the backup file.


