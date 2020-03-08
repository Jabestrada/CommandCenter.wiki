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