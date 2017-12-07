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
    - [Reverting a Migration](#reverting-a-migration)
- [CLI Reference](http://www.learnentityframeworkcore.com/migrations/commands/cli-commands) list of EFC commands for use in a terminal/command-prompt

## Learn EntityFrameworkCore

Before you begin messing with the database, you should first do a short tutorial to get acquainted with EntityFrameworkCore. 

See [Database Tutorial](Database-Tutorial) for a link to the tutorial, and some fixes to common issues with it.

## Code-First Approach

### DbContext

(WIP)

### Models

(WIP)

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

When you create a migration, two files are generated:

- TIMESTAMP_MyMigration.cs
    - Up() describes what will happen to the database when this migration is applied
    - Down() describes what will happen to the database when this migration is reverted
- TIMESTAMP_MyMigration.Designer.cs
    - describes the new structure (if different from existing) for tables included in this migration

## NadekoBot Specifics

### NadekoBot DbContext

The main `DbContext` for NadekoBot is the `NadekoContext` class, defined in **NadekoContext.cs** along with a `DbContextFactory` class.

The `NadekoContext` class includes several `DbSet` properties, but only 22 (out of 65) of the sqlite database tables *appear* to be represented here. See [NadekoBot Models](#nadekobot-models) for an explanation.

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
- Relationships(?)
    - ClubApplicants (in relationship with ClubInfo:DbEntity)
    - ClubBans (in relationship with ClubInfo:DbEntity)

When writing a new model, or changing an existing one, it is important to remember that

1. Some models may be defined inside a file of a different name
2. All models should extend the `DbEntity` class unless you don't need `Id` and `DateAdded` fields
3. Pay attention to your changes! Whatever changes you make should have a common purpose, so that your next Migration can be appropriately named.

### NadekoBot Migrations

It's a good idea to give appropriately descriptive names to your migrations. Some examples include:

- `Create_MarineAnimals` to say that this migration will add a new table named MarineAnimals to the database
- `Refactor_MarineAnimals_v2` to cover a heavily refactored MarineAnimals table structure, which we'll reference as version 2
- `Add_Habitat_to_MarineAnimals` for a migration that adds a new field, Habitat, to the MarineAnimals table
- `Modify_MarineAnimals_Habitat_ByteEnum` for a migration that changes the MarineAnimals.Habitat field data type to one compatible with an Byte enum
- `Limit_MarineAnimals_Species_120` for a migration that adds a constraint to the MarineAnimals.Species field of 120 character limit
- `Default_MarineAnimals_Depth_Null` for a migration that changes the default value of the MarineAnimals.Depth field to Null
- `Delete_MarineAnimals_Popularity` for a migration that removes the Popularity field (column) from the MarineAnimals table

## Workflow

### Creating a New Model
1. Create a new file, **MyModel.cs** in `NadekoBot.Core/Services/Database/Models`
2. Inside of **MyModel.cs**, define your model (and possibly other related models and enums)
    1. Each model class should extend DbEntity (unless it is an exception noted in [NadekoBot Models](#nadekobot-models))
    2. Each model class should declare its columns as fields
    3. If the model should be related to a collection of another model, add a field of type Collection<OtherModel> (where Collection is a List, HashSet, etc)
4. If you have any constraints for a field, add an [ConstraintAttribute(ConstraintValue)] above the field declaration
3. Create a new migration called Create_MyModel: `dotnet ef migrations add Create_MyModel`
    1. Review the newly added **Create_MyModel.cs** and **Create_MyModel.Designer.cs** files to ensure this migration will do what you expect
4. Update your local database `dotnet ef database update`

(WIP)

### Modifying an Existing Model

1. 
2. 
3. 

(WIP)

### Reverting a Migration

You can downgrade the database to a specific Migration from its past. Specify which Migration you want to work off of, and the EF CLI will call the `Down()` function of each Migration that followed your target Migration.

For example, suppose the following is our migration history:
- Create_Temporary (Last, default)
- Create_Mistake
- Limit_Table_Field_Length
- Delete_Table_Field
- Create_Initial (First)
- 0 (revert all migrations)

Running `dotnet ef database update Limit_Table_Field_Length` will do the following:

1. Call Create_Temporary.Down()
2. Call Create_Mistake.Down()

This should revert the database to the structure it had before `Create_Mistake.Up()` was ever called (but this may not revert all data, just the structure).