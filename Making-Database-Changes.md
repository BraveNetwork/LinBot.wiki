The NadekoBot project uses the EntityFrameworkCore (EFC) package to automate much of the database creation and versioning.

Some devs may be familiar with EntityFramework 6 for ASP.NET in Microsoft Visual Studio, but EntityFrameworkCore is a bit different for Visual Studio Code.

- [Tutorial](#tutorial)
- [NadekoBot Specifics](#nadekobot-specifics)
- [CLI Reference](http://www.learnentityframeworkcore.com/migrations/commands/cli-commands) list of EFC commands for use in a terminal/command-prompt

## Tutorial

[Learn EntityFrameworkCore](http://www.learnentityframeworkcore.com/walkthroughs/console-application) is short tutorial for building a console app with EntityFrameworkCore.

### Known Issues

#### Migrations Add: Could not load type 'Microsoft.EntityFrameworkCore.Infrastructure.IDesignTimeServices'

Make sure to also install the following:

```
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Microsoft.EntityFrameworkCore.SqlServer.Design
```

Your **EFCoreDemo.csproj** should look like this:

```csproj
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>netcoreapp2.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="2.0.1" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="2.0.1" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer.Design" Version="1.1.4" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="1.1.0-msbuild3-final" />
  </ItemGroup>

  <ItemGroup>
    <DotNetCliToolReference Include="Microsoft.EntityFrameworkCore.Tools.DotNet" Version="1.0.0-msbuild3-final" />
  </ItemGroup>

</Project>
```

Restore the dependencies and try again:

```
dotnet restore
dotnet ef migrations add CreateDatabase
```

#### Database Update: Cannot Connect to Sql Server

You most likely don't have a working SQL server on your machine.  Since NadekoBot uses Sqlite anyway, let's use that instead!

Install the Sqlite providers

```
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.Sqlite.Design
```

Your **EFCoreDemo.csproj** should look like this:

```csproj
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>netcoreapp2.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="2.0.1" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" Version="2.0.1" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite.Design" Version="1.1.4" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="2.0.1" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer.Design" Version="1.1.4" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="1.1.0-msbuild3-final" />
  </ItemGroup>

  <ItemGroup>
    <DotNetCliToolReference Include="Microsoft.EntityFrameworkCore.Tools.DotNet" Version="1.0.0-msbuild3-final" />
  </ItemGroup>

</Project>
```

Change the **EFCoreContext.cs** file to `UseSqlite` instead of `UseSqlServer`:

```cs
// Comment out SqlServer
//optionsBuilder.UseSqlServer(@"Server=.\;Database=EFCoreDemo;Trusted_Connection=True;MultipleActiveResultSets=true");
// Use Sqlite instead!
// The data source should be a path to the db file, which is generated inside the bin folder
optionsBuilder.UseSqlite("Data Source=bin/Debug/netcoreapp2.0/EFCoreDemo.db");
```

Restore the dependencies and try again:

```
dotnet restore
dotnet ef database update
```

For more on Sqlite provider for EFC, see [Limitations](https://docs.microsoft.com/en-us/ef/core/providers/sqlite/limitations) and [Configuring DbContext](https://docs.microsoft.com/en-us/ef/core/miscellaneous/configuring-dbcontext)

#### Running the App: Table not found

This is most likely due to an incorrect `data source` path passed to `optionsBuilder.UseSqlite` or `optionsBuilder.UseSqlServer`

Most likely, the data source should be `bin/Debug/netcoreapp2.0/EFCoreDemo.db`

## NadekoBot Specifics

The main `DbContext` for NadekoBot is **NadekoContext.cs** which includes a Factory class and the `NadekoContext` class. The `NadekoContext` class includes several `DbSet` properties, but only 22 (out of 67) of the sqlite database tables are represented here.
