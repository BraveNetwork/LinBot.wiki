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

The main `DbContext` for NadekoBot is **NadekoContext.cs** which includes a Factory class and the `NadekoContext` class. The `NadekoContext` class includes several `DbSet` properties, but only 22 (out of 67) of the sqlite database tables are represented here.