While this repo comes with a [Windows Forms UI](https://github.com/Jabestrada/CommandCenter/tree/master/CommandCenter.UI.WinForms) for running commands, you might have specific needs that warrant another type of front-end, like a console or Web app. By design, the framework was built with the required extensibility to allow you to do so fairly easily.

# CommandCenter.Infrastructure
The following types that you'll need to build your own command-runner UI are located in the project [CommandCenter.Infrastructure](https://github.com/Jabestrada/CommandCenter/tree/master/CommandCenter.Infrastructure):
* [CommandsConfigurationXmlSource](https://github.com/Jabestrada/CommandCenter/blob/master/CommandCenter.Infrastructure/Configuration/CommandsConfigurationXmlSource.cs) - consumes the command definition file in XML format and outputs [CommandConfiguration](https://github.com/Jabestrada/CommandCenter/blob/master/CommandCenter.Infrastructure/Configuration/CommandConfiguration.cs) instances.
* [CommandsBuilder](https://github.com/Jabestrada/CommandCenter/blob/master/CommandCenter.Infrastructure/Factory/CommandsBuilder.cs) - accepts and uses [CommandConfiguration](https://github.com/Jabestrada/CommandCenter/blob/master/CommandCenter.Infrastructure/Configuration/CommandConfiguration.cs) objects to build [BaseCommand](https://github.com/Jabestrada/CommandCenter/blob/master/CommandCenter.Infrastructure/BaseCommand.cs) instances that are ready for execution; also responsible for expanding any configured tokens in the command definition file.
* [CommandsRunner](https://github.com/Jabestrada/CommandCenter/blob/master/CommandCenter.Infrastructure/Orchestration/CommandsRunner.cs) - accepts a list of [BaseCommand](https://github.com/Jabestrada/CommandCenter/blob/master/CommandCenter.Infrastructure/BaseCommand.cs) instances and is responsible for orchestrating the commands. 

# Process Flow
The process flow can be summed as follows:
1. Load the XML command definition file and pass root node to CommandsConfigurationXmlSource constructor.
2. Call CommandsConfigurationXmlSource.GetCommandConfigurations and pass output to CommandsBuilder constructor along with the list of configuration tokens.
3. At this point, your application requirements will dictate what to do next. If you wish to display the commands in an interactive interface, call CommandsBuilder.GetTokenizedConfiguration to get a list of tokenized CommandConfiguration instances and render accordingly. In this repo's [Windows Forms UI](https://github.com/Jabestrada/CommandCenter/tree/master/CommandCenter.UI.WinForms), the CommandConfiguration list is rendered in a TreeView control with checkboxes so that that user can select which commands will get executed. If your requirements don't need user interaction at all (such as an automated Console app), then you may proceed with command execution (described next).
4. Pass the list of CommandConfiguration instances to the [CommandsRunner](https://github.com/Jabestrada/CommandCenter/blob/master/CommandCenter.Infrastructure/Orchestration/CommandsRunner.cs) constructor. At this point, you can now call CommandsRunner.Run() and then evaluate its Boolean return value if command execution succeeded (true) or not (false). However, in most cases, you would want to subscribe to the CommandRunner's OnReportSent event to capture the reports sent by the commands in the chain. Even in a non-interactive environment, it is prudent to write the reports to a log file for later inspection if one or more commands fail.

While CommandsRunner has a Cancel method, its Run method is synchronous. To support cancellation, you have to run CommandsRunner.Run on a separate thread, and provide means for user input to call CommandsRunner.Cancel while Run is in-progress. Note that calling Cancel will result to a failed execution result and will trigger the Undo process. 

# Console App Client Pseudo-code
Below is pseudo-code for a Console app that fleshes out the process flow described above:

    // Add reference to assembly CommandCenter.Infrastructure.dll

    using CommandCenter.Infrastructure;
    using CommandCenter.Infrastructure.Configuration;
    using CommandCenter.Infrastructure.Factory;
    using CommandCenter.Infrastructure.Orchestration;
    using System;
    using System.Xml;
    ...

    public void RunCommands() {
        XmlDocument xmlDoc = new XmlDocument();
        xmlDoc.Load(_commandsConfigFile);
        var commandsConfigurationSource = new CommandsConfigurationXmlSource(xmlDoc);
        var commandsConfiguration = commandsConfigurationSource.GetCommandConfigurations();

        var commandsBuilder = new CommandsBuilder(commandsConfiguration);
        var commands = commandsBuilder.BuildCommands();

        /*
           // At this point, if you wish to display the commands in a UI, then do the following instead:
            var cmdBuilder = new CommandsBuilder(commandsConfiguration, commandsConfigurationSource.Tokens);
            yourRenderMethod(cmdBuilder.GetTokenizedConfiguration());
        */

        var commandsRunner = new CommandsRunner(commands);
        commandsRunner.OnReportSent += CommandsRunner_OnReportSent;

        var result = commandsRunner.Run() ? "succeeded" : "failed";
        Console.WriteLine($"Commands {result}");
     }

     private void CommandsRunner_OnReportSent(BaseCommand command, CommandReportArgs args) {
        Console.WriteLine(args.Message);
     }