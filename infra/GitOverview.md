# Using Git

This page collects all documentation on how to use `git` and GitHub with the GiellaLT infrastructure.

## Daily use

- [Download (clone) the repositories and set up your files](SetUpTheFiles.md)
- [Git basics](gitcommands.md): clients, authentication and the most common commands, on the command line and in Tower
- [Resolving conflicts using Tower](ConflictResolutionGUI.md) (work in progress)
- [Using FileMerge](../tools/FileMerge.md) to compare and merge files (macOS only)
- [Git settings on the Mac](GettingStartedOnTheMac.md#git-setups)

## Working with many repositories: `gut`

Most users will not need `gut`. It is made for running `git` operations on many repositories at once.

- [Install and set up `gut`](SetUpGut.md)
- [Usage examples](GutUsageExamples.md)
- [Command overview](GutDocumenation.md)

## Repository maintenance

- [Maintaining `.gitignore` files](Gitignore.md) (in Norwegian)
- [Distributing updates from templates](infraremake/HowToMergeUpdatesFromCore.md)
- [Private repositories](PrivateRepos.md)
- [Migrating data to Git LFS](migrating_to_gitlfs.md)
- [Revision history cleanup](HistoryCleanup.md)
- [Tagging and releasing spellers](../proof/SpellerReleaseProcedures.md)

## Historical documents

- [Migrating from svn to Git](MigratingToGit.md) (the May 2020 move)
- [Infrastructure upgrade and GitHub](InfraUpgradeAndGithub.md) (planning document from before the move)

Some resources are still in Subversion, see [our svn repositories](OurSVNRepositories.md) and [how to use svn](../tools/docu-svn-user.md).
