## Table of Content

- [Learn EntityFrameworkCore](#learn-entityframeworkcore) do the tutorial first please
- [Code-First Approach](#code-first-approach) why you can't just create tables willy-nilly
    - [DbContext](#dbcontext)
    - [Models](#models)
    - [Enums](#enums)
    - [Migrations](#migrations)
- [NadekoBot Specifics](#nadekobot-specifics) what is different with NadekoBot
    - [NadekoBot DbContext](#nadekobot-dbcontext)
    - [NadekoBot Models](#nadekobot-models)
    - [NadekoBot Migrations](#nadekobot-migrations)
- [Workflow](#workflow) general process of working with EFC Code-First in NadekoBot
    - [Creating a New Model](#creating-a-new-model)
    - [Modifying an Existing Model](#modifying-an-existing-model)
    - [Creating a Migration](#creating-a-migration)
    - [Updating a Database](#updating-a-database)
    - [Reverting an Applied Migration](#reverting-an-applied-migration)
- [CLI Reference](http://www.learnentityframeworkcore.com/migrations/commands/cli-commands) list of EFC commands for use in a terminal/command-prompt

## Learn EntityFrameworkCore

Before you begin messing with the database, you should first do a short tutorial to get acquainted with EntityFrameworkCore. 

See [Database Tutorial](Database-Tutorial) for a link to the tutorial, and some fixes to common issues with it.

## Code-First Approach

The code-first approach to application databases means that you first define all your tables as model classes.  Most fields that you give your model class will be interpreted as a column in your table, with a compatible data type.  Some fields help to determine one model's relationship to another model. 

Oftentimes, there is are syntax conventions to be aware of, such as a field named `Id` representing a primary key. See the [EF Core Conventions](http://www.learnentityframeworkcore.com/conventions) for more.

Once your models have been defined, along with any relationships, you can create what is called a migration.  The migration is a generated file that translates your model classes into database structures. When a migration is applied, your database will be structured according to your migration (and models).

This approach allows you to immediately see how your data will be used in the application, and allow you to keep your database structure synchronized with your code.

### DbContext

The database context is an object that handles the connection to the database, such as which engine to use and where to store the database. It also has some customization methods for fine-tuning how your models should relate to your tables.

[More on DbContext](http://www.learnentityframeworkcore.com/dbcontext)

### Models

Models are classes that define properties.  Models represent your tables, and the model fields represent table properties (or columns).

[More on Models](http://www.learnentityframeworkcore.com/model)

### Enums

It may be convenient to have fields (column names) like `Model.Type` stored as a non-negative integer (0,1,2,...) in the database, with human-friendly labels (like ) for writing code that uses that data.

For example, suppose we want to store Pokemon Types in the database as numbers, but refer to them as their actual names in code:

| PkmnId | Name | Type1 | Type2 |
| - | - | - | - |
| 0 | Squirtle | 3 | *null* |
| 1 | Kabuto | 8 | 3  |
| 2 | Litwick | 10 | 1 |

```cs
public enum PkmnType {
  Normal,   // 0
  Fire,     // 1
  Grass,    // 2
  Water,    // 3
  Electric, // 4
  Bug,      // 5
  Poison,   // 6
  Ground,   // 7
  Rock,     // 8
  Flying,   // 9
  Ghost,    // 10
  Psychic,  // 11
  Fighting, // 12
  Dark,     // 13
  Ice,      // 14
  Dragon,   // 15
  Steel,    // 16
  Fairy,     // 17
  Undetermined // 18
}

public function DamageCalc(Attack atk, Pokemon target) {
  // Super simplified version of Ground being immune to Electric
  if (atk.Type == PkmnType.Electric) {
    if (target.Type1 == PkmnType.Ground || target.Type2 == PkmnType.Ground) {
      damage = 0;
    }
  }
}

```

Some reasons why you wouldn't want to store the full names (as strings) in the database include:

- Renaming a type (say from Fire to Pyro) after data already exists in the database would be a tedious task
- Storing text (varchar) can be more expensive than numbers (byte)
- Sometimes you may want to use bitwise operations to store multiple types in a single cell (like how [Discord Permissions](https://discordapi.com/permissions.html) work)
- Magic (hard-coded) numbers and words are generally frowned upon as they make code unreadable and difficult to maintain

### Migrations

Think of *migrations* as the database equivalent of *git commits*.  You make some changes to a database model (or group of database models), and you want to ensure that whoever else is using the model(s) receives your changes without destroying their existing data. Migrations can be applied and reverted, just like git commits, but in order for them to be useful, **you must be aware of what changes your migration will be committing.**

However, migrations aren't exactly like git commits, in the sense that they are unaware of git branches.  When you apply migrations to your database and then switch branches, the database will retain the applied migrations but will be unable to revert them if the migration doesn't exist yet in the new branch.

When you create a migration, two files are generated:

- TIMESTAMP_MyMigration.cs
    - Up() describes what will happen to the database when this migration is applied
    - Down() describes what will happen to the database when this migration is reverted
- TIMESTAMP_MyMigration.Designer.cs
    - describes the new structure (if different from existing) for tables included in this migration

## NadekoBot Specifics

### NadekoBot DbContext

The main `DbContext` for NadekoBot is the `NadekoContext` class, defined in **NadekoContext.cs** along with a `DbContextFactory` class. This is where you will put any database configurations using the [Fluent API](http://www.learnentityframeworkcore.com/configuration/fluent-api/) and where you'll define most top-level models as a DbSet.

The `NadekoContext` class includes several `DbSet` properties, but only 22 (out of 67) of the sqlite database tables (models) are directly represented here, as many of the model files define several related models. See [NadekoBot Models](#nadekobot-models) for more on this.

### NadekoBot Models

There are 38 model files for NadekoBot, not fully spanning the set of database tables, and not all directly linked to a table.  Some of these model files define several classes, so they represent multiple tables in the database.

For example, the **BotConfig.cs** file contains class definitions for the following table models:

- BotConfig
- PlayingStatus
- RaceAnimal
- BlacklistItem
- EightBallResponse
- StartupCommand
- BlockedCmdOrMdl
- BlacklistType (an enum used by the BlacklistItem table)

Meanwhile, the **DbEntity.cs** file does not represent any table in the database, but acts as a parent class with two fields passed down to (almost) all other models:

- Id (int)
- DateAdded (DateTime? = DateTime.UtcNow)

Some exceptions to the DbEntity extension include:

- Interfaces (not actually models)
    - IIndexed
- Enums (not actually models)
    - PunishmentAction
    - BlacklistType
    - PrimaryPermissionType
    - SecondaryPermissionType
    - MusicType
    - ShopEntryType
    - XpNotificationType
    - WaifuUpdateType
    - ExcludedItemType
- Chained Extensions
    - GuildRepeater (extends Repeater which extends DbEntity)
- Join Tables (Many-to-Many Relationships)
    - ClubApplicants (joins together clubs and applicants)
    - ClubBans (joins together clubs and bans)

When writing a new model, or changing an existing one, it is important to remember that

1. Some models may be defined inside a file of a different name
2. All models should extend the `DbEntity` class unless they fit one of the cases listed above
3. Pay attention to your changes! Whatever changes you make should have a common purpose, so that your next Migration can be appropriately named.

### NadekoBot Migrations

Adding new migrations updates the **NadekoBotSqliteContextModelSnapshot.cs** file, which is used to set up and update your database whenever you run the bot.

You can see a list of which migrations have been added by browsing the `_EFMigrationsHistory` table of the database.

It's a good idea to give appropriately descriptive names to your migrations. Some examples include:

- `Create_MarineAnimals` to say that this migration will add a new table named MarineAnimals to the database
- `Refactor_MarineAnimals_v2` to cover a heavily refactored MarineAnimals table structure, which we'll reference as version 2
- `Add_Habitat_to_MarineAnimals` for a migration that adds a new field, Habitat, to the MarineAnimals table
- `Modify_MarineAnimals_Habitat_ByteEnum` for a migration that changes the MarineAnimals.Habitat field data type to one compatible with an Byte enum
- `Limit_MarineAnimals_Species_120` for a migration that adds a constraint to the MarineAnimals.Species field of 120 character limit
- `Default_MarineAnimals_Depth_Null` for a migration that changes the default value of the MarineAnimals.Depth field to Null
- `Delete_MarineAnimals_Popularity` for a migration that removes the Popularity field (column) from the MarineAnimals table

## Workflow

Note that the `dotnet ef` commands will only work inside of the NadekoBot.Core project directory, so make sure to change into that directory before running these commands.

### Creating a New Model
1. Create a new file, **MyModel.cs** in `NadekoBot.Core/Services/Database/Models`
2. Inside of **MyModel.cs**, define your model (and possibly other related models and enums)
    1. Each model class should extend DbEntity (unless it is an exception noted in [NadekoBot Models](#nadekobot-models))
    2. Each model class should declare its columns as fields, and each field should have a Getter and Setter
    3. If the model should be related to another model, see [EF Core Relationships](http://www.learnentityframeworkcore.com/relationships) for guidance
    4. If you have any constraints for a field, you can add an attribute from [EF Core Data Annotation Attributes](http://www.learnentityframeworkcore.com/configuration/data-annotation-attributes)
3. Inside of **NadekoContext.cs** add a new `#region ... #endregion` to `OnModelCreating()` and add any additional configurations you may need, such as unique indexing or the [Many-to-Many workaround](http://www.learnentityframeworkcore.com/configuration/many-to-many-relationship-configuration). See [Fluent API](http://www.learnentityframeworkcore.com/configuration/fluent-api) for a list of what's available.
4. Create a new migration called `Create_MyModel`, following the steps in [Creating a Migration](#creating-a-migration)
5. [Update your database](#updating-the-database)

### Modifying an Existing Model

1. Make your changes, such as a new [Relationship](http://www.learnentityframeworkcore.com/relationships) or [Configuration](http://www.learnentityframeworkcore.com/configuration)
2. [Create a new migration](#creating-a-migration) called something like `Modify_ModelName_Many2Many` or `Limit_ModelName_Property_Value`
3. [Update your database](#updating-the-database)

### Creating a Migration

Once you have made a series of related changes to some models, or create some new models, you are ready to create a migration.

1. Create a new migration `dotnet ef migrations add MyNewMigration`
2. Review the newly added **MyNewMigration.cs** and **MyNewMigration.Designer.cs** files to ensure this migration will do what you expect
3. If it doesn't look right, you can undo the most recent migration with `dotnet ef migrations remove`
4. When your migration looks good, you're ready to [update the database](#updating-the-database)

### Updating the Database

Adding a migration does not change the database until you run `dotnet ef database update` OR start up the bot (which uses the snapshot file to update the bot database).  It's a good idea to test your migrations on a debug database before starting up the bot.

#### Using the EF CLI on NadekoBot.Core

The EF CLI command `dotnet ef database update` uses the NadekoBot.Core project for building migrations and updating the database. This command will try to update `NadekoBot.Core/bin/Debug/data/NadekoBot.db` which may not exist until you create one yourself (or copy one from `src/NadekoBot`).

To update the src/NadekoBot Debug database, use the `-s` flag to specify the startup project:

```
dotnet ef database update -s ../src/NadekoBot/NadekoBot.csproj
```

#### Updating by Running the Bot

The NadekoBot project has a database-initializer, which will automatically update the database at runtime.

```
# Assuming you are in LinBot/src/NadekoBot
# Run the bot in Debug mode
dotnet run -C Debug
# Run the bot in Release mode
dotnet run -C Release
```

### Reverting an Applied Migration

You can downgrade the database to a specific Migration from its past, **as long as the migration exists on your current branch**. Specify which Migration you want to work off of, and the EF CLI will call the `Down()` function of each Migration that followed your target Migration.

For example, suppose the following is our migration history (as you can view with `dotnet ef migrations list`):

- 0 (revert all migrations)
- Create_Initial (First)
- Delete_Table_Field
- Limit_Table_Field_Length
- Create_Mistake
- Create_Temporary (Last, default)

Running `dotnet ef database update Limit_Table_Field_Length` will do the following:

1. Call Create_Temporary.Down()
2. Call Create_Mistake.Down()

This should revert the database to the structure it had before `Create_Mistake.Up()` was ever called (but this may not revert all data, just the structures).

#### Revert the src/NadekoBot Databases

In order to revert the runtime databases, you will also need to remove (which also deletes) all the migrations you want reverted. Running the bot will revert the database to the latest remaining migration.

At this time, there appears to be only one way to remove migrations, one-by-one, with `dotnet ef migrations remove`