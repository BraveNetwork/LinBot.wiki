The NadekoBot project uses the EntityFrameworkCore (EFC) package to automate much of the database creation and versioning.

Some devs may be familiar with EntityFramework 6 for ASP.NET in Microsoft Visual Studio, but EntityFrameworkCore is a bit different for Visual Studio Code.

- [Tutorial](#tutorial)
- [NadekoBot Specifics](#nadekobot-specifics)
- [CLI Reference](http://www.learnentityframeworkcore.com/migrations/commands/cli-commands) list of EFC commands for use in a terminal/command-prompt

## Tutorial

[Learn EntityFrameworkCore](http://www.learnentityframeworkcore.com/walkthroughs/console-application) is short tutorial for building a console app with EntityFrameworkCore.

### Known Issues

If you get this error

> Could not load type 'Microsoft.EntityFrameworkCore.Infrastructure.IDesignTimeServices'

Make sure to also install the following:

```
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Microsoft.EntityFrameworkCore.SqlServer.Design
```

Your **EFCoreDemo.csproj** should look like this:

```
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

## NadekoBot Specifics

The main `DbContext` for NadekoBot is **NadekoContext.cs** which includes a Factory class and the `NadekoContext` class. The `NadekoContext` class includes several `DbSet` properties, but only 22 (out of 67) of the sqlite database tables are represented here.
