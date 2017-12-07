## Table of Content

- [Learn EntityFrameworkCore](#learn-entityframeworkcore) do the tutorial first please
- [Code-First Approach](#code-first-approach) why you can't just create tables willy-nilly
- [Workflow](#workflow) general process of working with EFC Code-First
- [NadekoBot Specifics](#nadekobot-specifics) what is different with NadekoBot
- [CLI Reference](http://www.learnentityframeworkcore.com/migrations/commands/cli-commands) list of EFC commands for use in a terminal/command-prompt

## Learn EntityFrameworkCore

Before you begin messing with the database, you should first do a short tutorial to get acquainted with EntityFrameworkCore. 

See [Database Tutorial](Database-Tutorial) for a link to the tutorial, and some fixes to common issues with it.

## Code-First Approach

TBD

## Workflow

TBD

## NadekoBot Specifics

### DbContext

The main `DbContext` for NadekoBot is the `NadekoContext` class, defined in **NadekoContext.cs** along with a `DbContextFactory` class.

The `NadekoContext` class includes several `DbSet` properties, but only 22 (out of 65) of the sqlite database tables *appear* to be represented here. See [Models](#models) for an explanation.

### Models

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

Meanwhile, the **DbEntity.cs** file does not represent any table in the database, but acts as a parent class with two fields passed down to all other models:

- Id (int)
- DateAdded (DateTime? = DateTime.UtcNow)

### Migrations