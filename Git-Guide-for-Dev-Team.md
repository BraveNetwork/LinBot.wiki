# Git Guide for LinBot Dev Team

- [Requirements](#requirements)
- [Initial Project Set-Up](#initial-project-set-up)
- [Local Machine Set-Up](#local-machine-set-up)
- [Proper Workflow](#proper-workflow)
- [Updating NadekoBot](#updating-nadekobot)
- [Terminology](#terminology)

## Requirements

WIP

- Git (download and install git bundled with GitBash)
- Visual Studio Code (download and install)
    - Install C# plugins
    - Make sure you have .NET Core version that matches global.json version
    - Install C# plugins
    - Reload Visual Studio Code (VSCode)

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

1. In your local filesystem, open a new GitBash instance
2. In GitBash, navigate to your desired parent folder (like "Projects") `cd Documents/Projects`
3. Clone your LinBot repo `git clone https://github.com/{USERNAME_OR_ORGANIZATION}/LinBot.git`
4. Copy over any special config files for your bot. These are ignored by git for your protection, so any changes made to config files will need to be manually updated on each machine.

If the local machine will be used for developing new features, create your own personal development branch

5. Switch to development branch `git checkout develop`
6. Create personal branch `git checkout -b dev-{USERNAME}`
7. Start developing stuff!

## Proper Workflow

TBD

## Updating NadekoBot

TBD

### Special Files

Some files will most likely require attention due to our initial project set up:

- **credentials.json** This should persist with your changes since it is gitignored and because we *should* have fixed the erroneous `git add -f credentials.json` from Kwoth's NadekoBot repo.
- **docs** This may cause a conflict. You will need to remove any incoming docs files from Kwoth's update if you wish to have your own documentation.
- **README** This will cause a conflict. Remove Kwoth's changes because it is irrelevant to our project. Keep our changes.

## Terminology

WIP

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