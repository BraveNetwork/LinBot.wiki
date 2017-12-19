This document is based on [NadekoBot v2.9.0](https://github.com/Kwoth/NadekoBot/releases/tag/2.9.0)

Most of the sample code can be pulled and run from the [LinBot/example branch](https://github.com/NetworkFrontier/LinBot/tree/example). Just don't forget to update the credentials file!

## Table of Content

- [Recommendations](#recommendations)
- [Overview](#overview)
- [Modules and Services](#1-modules-and-services)
- [Public Tasks](#2-public-tasks)
- [Command Strings](#3-command-strings)
- [Response Strings](#4-response-strings)
- [Database Models](#5-database-models)
- [Database Queries](#6-database-queries)

## Recommendations

Before you attempt to add a new command it is **HIGHLY** recommended that you use a powerful code editor or development environment like [Microsoft Visual Studio Community](https://www.visualstudio.com/vs/community/) or [Visual Studio Code](https://code.visualstudio.com/) (with [C# plugins](https://code.visualstudio.com/docs/other/dotnet)).  Such tools will give you the benefit of:

- Viewing object types when hovering over a variable
- Viewing method descriptions when hovering over a command
- Suggested methods when typing a chain of methods or properties
- Auto-completed code
- Compile-time and syntax errors/warnings in real-time
- Tracking your file changes (via [git](https://git-scm.com/downloads))

### Further Reading

- [Discord .NET Command Guide](https://discord.foxbot.me/docs/guides/commands/commands.html) gives a look under-the-hood of NadekoBot for module and command requirements
- [Discord .NET API Documentation](https://discord.foxbot.me/docs/api/) for the main C# library NadekoBot uses
- [Official C# Programming Guide](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/)

## Overview

### To add a new command, you will need the following files:

- `NadekoBot.Core/Modules/MyModule/MyModule.cs` main (partial) class definition for your module
- `NadekoBot.Core/Modules/MyModule/MyNewCommands.cs` main class for defining your command tasks
- `NadekoBot.Core/Modules/MyModule/Services/MyModuleService.cs` main service class for your module (or submodule)
- `src/NadekoBot/_strings/cmd/command_strings.json` for adding your command information
- `src/NadekoBot/_strings/ResponseStrings.{lang}.json` where {lang} is your desired language identifier (like `en-US`), for defining all responses for your commands

### If your commands will require new Database Models, you will also need:

- `NadekoBot.Core/Services/Database/Models/SomeModel.cs` where you define properties for you database models
- `NadekoBot.Core/Services/Database/NadekoContext.cs` where you configure your model properties using [Fluent API](http://www.learnentityframeworkcore.com/configuration/fluent-api), and for setting up many-to-many relationships
- `NadekoBot.Core/Migrations` where your database migration will be generated, to update the database structure with your new models (or changes to existing models)
- `NadekoBot.Core/Services/Database/Repositories/Impl/SomeModelRepository.cs` where you implement any common database queries for a specific database model
- `NadekoBot.Core/Services/Database/Repositories/ISomeModelRepository.cs` where you set up the interface for querying your database model
- `NadekoBot.Core/Services/Database/UnitOfWork.cs` where you declare and define a SomeModelRepository property for uow
- `NadekoBot.Core/Services/Database/IUnitOfWork.cs` where you set up the interface for interacting with SomeModelRepository via uow

## 1. Modules and Services

First, decide where your new command(s) will live: in a new module, or in an existing one. 

### Creating a new module

Every module must first use `Discord.Commands` and have a service file that implements `INService.cs` in order to be recognized as a module service by Discord.NET.  The service file is a good place to define all your module- or submodule-related helper methods, especially for accessing the database.  This is convenient for any other submodules that need to use these helper methods, as they can simply include this service and use it in their own Tasks.

1. Create a new folder inside of `NadekoBot.Core/Modules` and name it `Example`
2. Inside of the `NadekoBot.Core/Modules/Example` directory, add a new folder named `Services` and add a new file named `ExampleServices.cs`. 
    1. It should be in the namespace `NadekoBot.Modules.Example.Services`, have a `using NadekoBot.Core.Services;` statement, and implement `INService`
    2. If you will be accessing the database for anything, you should declare a `DbService` private readonly variable and initialize it from a passed argument in the constructor. The `DbService` will be used to create `UnitOfWork` instances for making LINQ database queries, so you will need to add `using` statements for `System.Linq` and `System.Core.Services.Database.Models`
    3. See [LinBot's Example/Services/ExampleService.cs](https://github.com/NetworkFrontier/LinBot/blob/example/NadekoBot.Core/Modules/Example/Services/ExampleService.cs) for sample code
3. Add a new file to `NadekoBot.Core/Modules/Example` named `Example.cs`
    1. It should be in the namespace `NadekoBot.Modules.Example`, hava a `using Discord.Commands;` statement, and `extend NadekoTopLevelModule<ExampleService>`
    2. If you plan on having multiple submodules (or command groups), make `Example.cs` a `partial class`
    3. See [LinBot's Example/Example.cs](https://github.com/NetworkFrontier/LinBot/blob/example/NadekoBot.Core/Modules/Example/Example.cs) for sample code
4. Continue on to [Modifying an existing module](#modifying-an-existing-module) for setting up your submodule (command group).

### Modifying an existing module

Your submodule (or command group) is where you will define one or more related commands as Tasks (see [Public Tasks](#2-public-tasks)) and call on whichever service files provide the helper methods needed to complete these tasks.

1. Inside your desired module directory (`NadekoBot.Core/Modules/{SomeModule}`), create a new file `MyNewFeatureCommands.cs`
    1. It should be in the namespace `NadekoBot.Modules.{SomeModule}`, inside of the `{SomeModule}` partial class, extend `NadekoSubmodule`, and have a using statement for `System.Threading.Tasks`, `Discord`, `Discord.Commands` and `NadekoBot.Common.Attributes`
    2. If `{SomeModule}.cs` is not a partial class, make it one.
    3. You should also add the `[Group]` attribute above the `MyNewFeatureCommands` class to mark it as a command group.
    3. If you will be calling on commands for other modules, or for accessing the database through the current module's services, you should add the relevant `{SomeModule}Service.cs` files as private readonly variables and also include the using statement for `NadekoBot.Modules.{SomeModule}.Services`
2. See [LinBot's Example/MyNewFeatureCommands.cs](https://github.com/NetworkFrontier/LinBot/blob/example/NadekoBot.Core/Modules/Example/MyNewFeatureCommands.cs) for sample code

## 2. Public Tasks

Most commands should be written as a public Task.  If your task is meant to run asynchronously, specify `async` and make sure you use `await` when you call on other tasks from inside the method body. For example:

```csharp
public async Task MyCommand(string text)
{
    await Context.Channel.SendMessageAsync(text).ConfigureAwait(false);
}
```

Your command should also specify certain attributes above its definition that tell NadekoBot some important information about your command. You can find details about the NadekoBot attributes in `NadekoBot.Core/Common/Attributes` and for the Discord.NET attributes, check the [Discord.NET API Docs](https://discord.foxbot.me/docs/api/Discord.Commands.html)

```csharp
[NadekoCommand, Usage, Description, Aliases] // Required. Tells Nadeko to get information about this command from `src/NadekoBot/_strings/cmd/command_strings.json`
[OwnerOnly] // Optional. Specifies that this command can only be used by the bot owner
[RequireContext(ContextType.Guild)] // Optional. Specifies that this command can only be used in a Guild (not in a DM)
public async Task MyCommand(string text)
{
    await Context.Channel.SendMessageAsync(text).ConfigureAwait(false);
}
```

An exception to these rules is if you have proxy commands that call on a `private async Task`. In this case, your `public Task` will pass its user-provided arguments to the `private async Task` which will call `await` on some other Task. For example:

```csharp
[NadekoCommand, Usage, Description, Aliases]
[RequireContext(ContextType.Guild)]
public Task MentionUser(ulong userId) => SendText("<@"+userId+">");

[NadekoCommand, Usage, Description, Aliases]
[RequireContext(ContextType.Guild)]
public Task MentionUser(IUser user) => SendText("<@"+user.Id+">");

[NadekoCommand, Usage, Description, Aliases]
[RequireContext(ContextType.Guild)]
public Task MentionChannel(ulong channelId) => SendText("<#"+channelId+">");

[NadekoCommand, Usage, Description, Aliases]
[RequireContext(ContextType.Guild)]
public Task MentionChannel(IChannel channel) => SendText("<#"+channel.Id+">");

private async Task SendText(string text)
{
    // Send the text via the same channel
    await Context.Channel.SendMessageAsync(text).ConfigureAwait(false);
    return;
}
```

## 3. Command Strings

In order for your command info to be accessible (and compatible with `.h .mycommand`) you must add it to `src/NadekoBot/_strings/cmd/command_strings.json`. Note that a comma (`,`) is required to separate each item in order to be valid JSON formatting.

```json
{
  "mynewcommand": {
      "Cmd": "mynewcommand mnc",
      "Desc": "Example command that accepts some text and a number. Returns an Error Message if text is empty. Fails if no arguments provided.",
      "Usage": [
        "{0}mnc \"Some Text\"",
        "{0}mnc \"Some Text\" 3",
        "{0}mnc SomeText",
        "{0}mnc SomeText 3"
      ]
    },
    "mentionuser": {
      "Cmd": "mentionuser mu",
      "Desc": "Example command that returns a message mentioning a user",
      "Usage": [
        "{0}mu @User",
        "{0}mu 123123123"
      ]
    },
    "mentionchannel": {
      "Cmd": "mentionchannel mc",
      "Desc": "Example command that returns a message mentioning a channel",
      "Usage": [
        "{0}mc #channel",
        "{0}mc 123123123"
      ]
    }
  }
```

- `"mycommand" : { ... }` is the exact name of your public Task, with all lowercase letters.
- `"Cmd" : "mycommand mc"` specifies that both `{prefix}mycommand` and `{prefix}mc` will trigger this command.
- `"Desc" : "An example function"` is the description that will appear when `.h .mycommand` is called.
- `"Usage": [ "{0}mc arg", "{0}mc arg optionalarg" ]` is a list describing different ways of using the command, where `{0}` is the command prefix.


## 4. Response Strings

To avoid hard-coding response text in your C# classes, add any phrases you might need to `src/NadekoBot/_strings/ResponseStrings.{lang}.json` where {lang} is your desired language identifier (like `en-US`). Note that a comma (`,`) is required to separate each item in order to be valid JSON formatting.

```json
{
  "example_mynewfeature_success": "You gave me some text {0} and a number {1}",
  "example_mynewfeature_emptystring": "You didn't provide any text!"
}
```

- `"example_"` specifies which module this response is for
- `"mynewfeature_"` helps you keep track of what command group your response is for
- `"success"` and `"emptystring"` are examples of different response keywords to help you remember the context of the response
- `"example_mynewfeature_success"` is a response key that is used in functions such as `GetText(key, arg0, arg1)` and `ReplyConfirmLocalized(key, arg0)`
- `{0}`, `{1}`, `{2}`, etc. are [C# String.Format arguments](https://msdn.microsoft.com/en-us/library/system.string.format(v=vs.110).aspx#Format1_Example) which correspond to the variables you included with the response key. It is important that your argument count matches the number of arguments provided in the `GetText` methods, otherwise you will receive a formatting error when using your commands.

NOTE: While the response key includes the module, you should not include it when calling the `GetText` or `Reply{Confirm|Error}Localized` commands from inside your module:

```csharp
namespace NadekoBot.Modules.Example { // Inside the Example Module
    public partial class Example {
        // ...
        private string SomeHelperMethod() {
            // Don't include "example_" here, even though the ResponseString.json uses "example_mynewfeature_success"
            return GetText("mynewfeature_success", arg0, arg1);
        }
    }
}
```


## 5. Database Models

*TODO: Go into more depth with sample code*

For now, check out [Database Changes in LinBot](https://github.com/NetworkFrontier/LinBot/wiki/Database-Changes-in-LinBot) to get acquainted with NadekoBot's database design.

Skip this if you don't need to make new models, or if you don't need the database.


## 6. Database Queries

*TODO: Go into more depth with sample code*

For now, take a look at this [LINQ cheat sheet](https://code.msdn.microsoft.com/101-LINQ-Samples-3fb9811b) to get familiar with forming your queries.

Most of the queries you write will go in either a `MyModuleCommandService.cs` for making queries on various database models related to your command group, or `MyDatabaseModelRepository.cs` for making queries on a specific database model (called a set). Check out some of the existing modules for examples.

If any of the database model records you create have a `Foreign Key` you should go through its relative's repository when adding the record to the database. For example, look at the following code for adding a new Whitelist item to the database. The Whitelist item has a foreign key to BotConfig and must be added through the BotConfigRepository (accessed by UnitOfWork uow).

```csharp

public bool AddItemToGroup(ulong id, GlobalWhitelistType type, GlobalWhitelistSet group)
{
    using (var uow = _db.UnitOfWork)
    {
        var bc = uow.BotConfig.GetOrCreate();
        uow._context.SaveChanges();

        // First GetOrCreate the WhitelistItem given id and type
        var item = bc.GlobalWhitelistMembers
                .Where( x => x.ItemId.Equals(id) )
                .Where( x => x.Type.Equals(type) )
                .FirstOrDefault();
        
        if (item == null) { // Create a new item
            item = new GlobalWhitelistItem
            {
                ItemId = id,
                Type = type
            };
            bc.GlobalWhitelistMembers.Add(item);
            //uow._context.Set<GlobalWhitelistItem>().Add(item); // don't do this as it sets BotConfigId to null!
            uow._context.SaveChanges(); // make sure the item is in the database before using it for the join table record

            // create a new join table record that relates this item to the provided group
            // This is okay because we explicitly specified both foreign keys!
            uow._context.Set<GlobalWhitelistItemSet>().Add(new GlobalWhitelistItemSet
            {
                ListPK = group.Id,
                ItemPK = item.Id
            });
        } else {
            // Second Check that id is not already in the group
            var itemInGroup = group.GlobalWhitelistItemSets
                .FirstOrDefault(x => x.ItemPK == item.Id);

            if (itemInGroup != null) return false; // already exists!
            
            // Third Create a new WhitelistItemSet
            itemInGroup = new GlobalWhitelistItemSet
            {
                ListPK = group.Id,
                ItemPK = item.Id
            };

            // Finally add the WhitelistItemSet
            uow._context.Set<GlobalWhitelistItemSet>().Add(itemInGroup); // This is okay because we explicitly specified both foreign keys!
        }
        uow.Complete();
    }
    return true;
}

```