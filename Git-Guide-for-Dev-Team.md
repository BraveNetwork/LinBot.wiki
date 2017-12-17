# Git Guide for LinBot Dev Team

If you are not yet familiar with `git`, please take 15 minutes to try out this short [Git Tutorial](https://try.github.io/levels/1/challenges/1).

- [Requirements](#requirements)
- [Initial Project Set-Up](#initial-project-set-up)
- [Local Machine Set-Up](#local-machine-set-up)
- [Proper Workflow](#proper-workflow)
- [Updating NadekoBot](#updating-nadekobot)
- [Terminology](#terminology)

## Requirements

- [Git](https://git-scm.com/downloads) (bundled with the command-line interface, GitBash)
- Optionally, there are several [graphic interfaces](https://git-scm.com/downloads/guis) available for working with `git`
- [Visual Studio Code](https://code.visualstudio.com/) (lightweight code-editor by Microsoft, with built-in `git` commands)
    - Change user settings to disable telemetry (File>Preferences>Settings and add `"telemetry.enableTelemetry": false,`)
    - Install some plugins (you will need to reload VS Code after installing plugins)
        - [C# and .NET for VS Code](https://code.visualstudio.com/docs/other/dotnet)
        - [Docker](https://marketplace.visualstudio.com/items?itemName=PeterJausovec.vscode-docker)
        - [gitignore](https://marketplace.visualstudio.com/items?itemName=codezombiech.gitignore)
        - (optional) [Git Lens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) for file comparisons and inline blame history (who did what in a file)
        - (optional) [Git History](https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory) for a visual log of all branches and commits
        - [Powershell](https://marketplace.visualstudio.com/items?itemName=ms-vscode.PowerShell)
    - Make sure you have installed the [.NET Core version](https://github.com/dotnet/core/tree/master/release-notes/download-archives) that matches your current `global.json` version. You may need to create an environment variable `MSBuildSDKsPath` and set it to the appropriate path.
       - On Windows:
           - Navigate to `Control Panel\System and Security\System` > `Advanced System Settings` > `Environment Variables`
           - Add a `New` variable named `MSBuildSDKsPath`
           - Set the variable value to `C:\Program Files\dotnet\sdk\1.1.4-servicing-005176\Sdks` or whatever your path may be
- Whatever else is needed according to the [NadekoBot Docs](http://nadekobot.readthedocs.io/en/latest/guides/From%20Source/)
## Initial Project Set-Up

Follow these steps to create a new project based on NadekoBot. 

***NOTE: This is only if you want to create a new GitHub repository to replace this current one. Skip down to [Local Machine Set-Up](#local-machine-set-up) if you want to start developing on this repository.***

1. On GitHub, click the **Fork** button at the top of the NadekoBot page https://github.com/Kwoth/NadekoBot
2. On the settings page for your new NadekoBot Fork, rename the fork to `LinBot`
3. In your local filesystem, open a new GitBash instance
4. In GitBash, navigate to your desired parent folder (like "Projects") `cd Documents/Projects`
5. Clone your LinBot repo `git clone https://github.com/{USERNAME_OR_ORGANIZATION}/LinBot.git`

### Set Up Remote for NadekoBot

Set up a new remote for Kwoth's NadekoBot (because `origin` refers to our LinBot)

6. In GitBash, navigate into the LinBot folder `cd LinBot`
7. Create a new remote. `git remote add nadeko https://github.com/Kwoth/NadekoBot.git` We'll call it `nadeko`, but StackOverflow answers will likely call it `upstream`
8. Check to see that it worked with `git remote show nadeko`
9. Load all of the NadekoBot project to complete the nadeko remote settings `git fetch nadeko`
10. Check how the nadeko remote is configured with `git remote show nadeko`

### Set Up Master Branch

If you don't want to work off of the latest NadekoBot code, follow these next steps for setting the LinBot **master** branch to sync with a specific NadekoBot release/tag/branch

11. View a list of available branches (for all remotes) `git branch -a`
12. View a list of available tags (for our LinBot) `git tag`
13. Switch to a specific branch/tag/release in NadekoBot `git checkout tags/1.8.4` or `git checkout nadeko/1.9`
14. Create a new branch copied from the current branch. `git checkout -b master`
15. Push the master branch to the upstream LinBot on GitHub `git push origin master`
16. On GitHub, go to LinBot's settings/branches and change the default branch to `master`
17. On GitHub, go to LinBot's code/branches and delete all branches except for `master`.
18. In GitBash, fetch all changes and prune old branches `git fetch origin --prune`

### Additional Changes

Some special files we will need to be wary of when updating

#### Remove Old Docs

Kwoth's docs are meant for NadekoBot. We shouldn't keep them around as they may not match our LinBot. We won't add docs to the .gitignore since we may decide to create our own docs in the future.

```
# Remove from tracking
git rm -r --cached docs
# Delete docs (may need to do this manually in File Explorer)
rmdir docs
# Commit our changes
git commit -m "Removed docs from tracking!"
```

#### Remove Credentials

The credentials file was erroneously force-added in Kwoth's NadekoBot repo, causing it to be tracked despite its entry in .gitignore; we fix this by removing it from tracking: 

```
# Remove from tracking
git rm --cached src/NadekoBot/credentials.json
# Commit our changes
git commit -m "Removed credentials from tracking!"
```

#### Create our own README

Overwrite Kwoth's README to match our LinBot. When ready, add and commit your changes.

```
git add README.md
git commit -m "Updated README"
```

#### Push our changes to master

```
git push origin master
```

### Set Up Develop Branch

The master branch will be the only branch that should matter to the live LinBot on AWS. As such, we should only push stable releases to it. For development, we should push our changes to temporary branches and create [Pull Requests on GitHub](https://github.com/NetworkFrontier/LinBot/pulls) to merge the temporary branches with our designated development branch, `develop`

19. In GitBash, create a new `develop` branch `git checkout -b develop`
20. Push the develop branch to GitHub `git push origin develop`
21. In GitHub, go to LinBot's settings/branches and set up protection for `master` and `develop` as you see fit. For example, the `develop` branch should require pull request reviews, and `master` branch should be restricted so that only experienced people can push to it.

## Local Machine Set-Up

Follow these steps for each machine that needs access to the LinBot Repo.

### Clone the LinBot Repo

#### Using GitBash

1. In your local filesystem, open a new GitBash instance
2. In GitBash, navigate to your desired parent folder (like "Projects") `cd Documents/Projects`
3. Clone your LinBot repo `git clone https://github.com/{USERNAME_OR_ORGANIZATION}/LinBot.git`

#### Using VS Code

1. Start up Visual Studio Code and on the welcome tab, click `Clone Git repository...`
2. Type your repo url, like `https://github.com/{USERNAME_OR_ORGANZATION}/LinBot.git` and press ENTER/RETURN
3. Type a parent directory such as `C:\Users\{USERNAME}\Documents\GitProjects\` and press ENTER/RETURN
4. Wait for the clone to finish. When prompted, click `Open Repository`
5. Wait for the project to finish loading its necessary C# dependencies.
6. You may be asked to perform a package restore. Click `Restore`. If it fails, you may need to verify that your  environment variable `MSBuildSDKsPath` is set to the correct .NET Core version's SDK path. See [Requirements](#requirements). You may need to restart VS Code for the environment variable to be loaded.
7. When all package dependencies have been successfully loaded (see your Output panel), you are ready to start working with the project code.

#### Configure Local Repo

In your local filesystem, copy over any special config files for your bot. These are ignored by git for your protection, so any changes made to config files will need to be manually updated on each machine.

#### A Note About VS Code

If you try to run LinBot from within VS Code, using the terminal panel with `dotnet run -c Release --project path/to/NadekoBot.csproj", you may get an error that says `BotCredentials | credentials.json is missing` even if the file is right where it's supposed to be.  To get around this, use a separate shell (GitBash works) to run the bot via `dotnet`.

### Make A Personal Branch

If the local machine will be used for developing new features, create your own personal development branch

#### Using GitBash

1. Switch to development branch `git checkout develop`
2. Create personal branch `git checkout -b dev-{USERNAME}`
3. Start developing stuff!

#### Using VS Code

1. Click on the bottom left corner where there is a branch symbol (Y) followed by the branch name (likely `master`)
2. Scroll down and click on `origin/develop`
3. Again, click on the bottom left corner, `develop`, but when the list loads this time, click `+ Create new branch`
4. Type your branch name, such as `dev-{USERNAME}`, and press ENTER/RETURN
5. Start developing stuff!

## Proper Workflow

TBD

## Updating NadekoBot

The process for updating is as follows:

1. Clean up your current branch so that you have no unstaged or uncommitted changes, and so it is up-to-date with the origin branch. Use `git status` to check the status of your branch, and `git fetch origin my-branch` to receive any changes made to `my-branch` from `origin/my-branch`.
2. Fetch the desired upstream branch from the remote nadeko with `git fetch nadeko 1.9` replacing 1.9 with the branch name or "tags/{tag}" of the release you wish to update to.
3. If you don't expect a lot of changes in this update, you can now perform a `git diff my-branch nadeko/1.9` to review any differences between your branch and the update. Keep in mind that this can get very verbose.
4. Attempt a merge. You can do this in your current branch or in a temporary branch (`git checkout -b temp-my-branch`) if you aren't ready to merge yet. See [Attempt to Merge](#attempt-to-merge)
5. If merge fails with conflicts, you can handle the conflicts manually (see [Potential Conflicts](#potential-conflicts) for examples), or abort with `git merge --abort`
6. If proceeding with the merge, add and commit your fixes for the conflicts if any exist. Don't forget to try running a test bot to ensure that it works as expected.
7. Assuming no one else has modified your current branch since we began the merge, push your branch `git push origin my-branch`
8. On GitHub, create a pull request for pulling `my-branch` into `develop`. A reviewer will approve it, complete the pull request, and pull into the `master` branch when ready.

### On the Bot Hosting Server

1. After the **origin:master** branch has been updated, login to your bot-hosting server (like VPS) and stop the bot.
2. If this is the first time you will be updating the bot via git, you will need to [Clone the LinBot Repo](#clone-the-linbot-repo)
    1. After cloning, you should copy over your **credentials.json** and **NadekoBot.db**
        1. `cp old/path/to/credentials.json LinBot/src/NadekoBot/credentials.json`
        2. `cp old/path/to/NadekoBot.db LinBot/src/NadekoBot/bin/Release/netcoreapp2.0/data/NadekoBot.db`
    2. `cd LinBot`
3. Make sure you are on the master branch, and pull the latest changes
    1. `git checkout master`
    2. `git pull origin master`
4. Be sure to check what changes were made to **credentials_example.json** and edit your **credentials.json** accordingly
5. Restart the bot. This will also update the database to the latest migration.
    1. `dotnet restore`
    2. `cd src/NadekoBot`
    3. `dotnet run -c Release`

### Attempt to Merge

If you just want do a test run of a merge, you can create a temporary branch like this:

```
# (Assuming you are on the branch that need updating)
# Switch to a new copy of your current branch
git checkout -b my-branch-test
# Attempt merge with nadeko/1.9 or whatever remote branch/tag you desire
git merge nadeko/1.9
# Take some time to assess the changes
git status
gitk
# When done probing the effects of the merge, return to your initial branch (you may be prompted to add/remove some changes before checking out)
git checkout my-branch
# If done with the test branch, delete it
git branch -d my-branch-test
```

If you are ready to attempt a merge on your current branch, do the following:

```
# (Assuming you are on the branch that need updating)
# Attempt to merge
# The optional part, "| grep CONFLICT", will report to us only the conflicting files if there are merge conflicts
git merge nadeko/1.9 --no-ff --no-commit | grep CONFLICT
# For more information, you can check the status
git status
# For more information, you can also view a visual representation of the branch
gitk
# If this is not what you wanted, abort
git merge --abort
# Else, (In a file editor) Make your changes to the conflicting files as necessary
# Finally commit your changes and the merge
git commit -m "Merged nadeko/1.9 into my-branch"
```

### Potential Conflicts

Some files will most likely require attention due to our initial project set up:

- **credentials.json** This should persist with your changes since it is gitignored and because we *should* have fixed the erroneous `git add -f credentials.json` from Kwoth's NadekoBot repo.
- **docs** This may cause a conflict. You will need to remove any incoming docs files from Kwoth's update if you wish to have your own documentation. `git rm -r docs`
- **README** This may cause a conflict. Remove Kwoth's changes because it is irrelevant to our project. Keep our changes. 

## Terminology
More definitions will be added here over time.  For full specs, see the [official git documentation](https://git-scm.com/doc).

For quick reference, check out this [Cheat Sheet](https://services.github.com/on-demand/downloads/github-git-cheat-sheet.pdf)

### Remote
A reference to an external repository. By default, `origin` denotes the project source `git@github.com:{USERNAME}/MyProject.git`. You can create many remotes pointing to various other projects, and use their name to specify which one you want to push/fetch/pull:

```
# Fetch changes from a specific remote
git fetch MY_REMOTE

# Fetch changes from a specific branch from a certain remote
git fetch MY_REMOTE/SOME_BRANCH

# Push your changes in the current branch to SOME_BRANCH from MY_REMOTE
git push MY_REMOTE SOME_BRANCH

# Create a new branch based on an existing branch from a certain remote

# Switch from your current branch to SOME_BRANCH from MY_REMOTE
git checkout MY_REMOTE/SOME_BRANCH
# Create a new branch based on the current branch (which is now MY_REMOTE/SOME_BRANCH)
git checkout -b NEW_BRANCH

```

You can view a list of your remotes with `git remote -v`

You can view information about a specific remote with `git remote show MY_REMOTE`

### Upstream 

Refers to the source of outgoing data to a downstream. The default remote, `origin`, is an upstream because it is the source of your local code.

### Downstream

Refers to the flow of incoming data from an upstream. For example, the LinBot repo is downstream from the NadekoBot repo because LinBot is a fork of NadekoBot; Your local cloned LinBot is downstream from your GitHub-hosted LinBot (origin) because you must push changes from local to GitHub for everyone else to see.