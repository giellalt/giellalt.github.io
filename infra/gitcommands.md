# Git basics

This document describes git clients, authentication and the basic commands for using git.
See also [the overview of all Git documentation](GitOverview.md).

## Clients

- **Graphical clients:** At UiT we use, and have a university licence for, [Tower](https://www.git-tower.com/).
  It is proprietary and costs money, but there is an option for academic institutions to get it for free.
  Any other graphical `git` client will also do.
- **Command line:** powerful, but arcane and with many pitfalls. Avoid it if you are not sure what you are doing.

## Authentication

You need a GitHub account, and write access to the repositories you want to push to. GitHub does not accept
your account password for `git` operations. Use one of these instead:

- **SSH** (recommended): [create an SSH key and add it to the ssh agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent), and add the key to your GitHub account.
- **HTTPS**: create a [Personal Access Token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens), and use it in place of the password.

If you use SSH with tools working on many repositories, such as [gut](SetUpGut.md), it can help to add the following
to your `.profile` or equivalent file, to make sure that the ssh agent has been in contact with GitHub:

```sh
ssh -T git@github.com &>/dev/null
```

## Basic commands

The table shows the commands both on the command line and in Tower (with links to the relevant Tower help page).

| Action                          | Git command line                  | Tower GUI                                                                                                                                                                                              | Tower keyboard shortcut                                                                                      |
| ------------------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| **Check out:**                  | `git pull`                        | [Click the Pull button](https://www.git-tower.com/help/guides/branches-and-tags/pull/mac)                                                                                                              | <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>                                                                 |
| **Get an overview:**            | `git status`                      | [open the relevant repo, click **Working Copy** under **Workspace** in the left sidebar](https://www.git-tower.com/help/guides/working-copy/inspect-changes/mac); consider viewing only modified files | <kbd>Cmd</kbd>+<kbd>1</kbd>                                                                                  |
| **Mark a file as committable:** | `git add file.txt`                | [Check-mark the file(s) to commit](https://www.git-tower.com/help/guides/working-copy/stage-changes/mac)                                                                                               | <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>E</kbd> (check-mark all files)                                          |
| **Check in locally:**           | `git commit -m "blabla" file.txt` | [Type in the commit field, click the Commit button](https://www.git-tower.com/help/guides/working-copy/commit-changes/mac)                                                                             | <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd>, write your message, <kbd>Cmd</kbd>+<kbd>Return</kbd> when done |
| **Check in globally:**          | `git push`                        | [Click the Push button](https://www.git-tower.com/help/guides/branches-and-tags/push/mac)                                                                                                              | <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>                                                                 |

If `git pull` results in a conflict, see [how to resolve conflicts using Tower](ConflictResolutionGUI.md).

## Merge vs rebase

See [this thread](https://stackoverflow.com/questions/804115/when-do-you-use-git-rebase-instead-of-git-merge),
especially the answers by Pace, Andrew Arnott (with a link to an archived post by Linus Torvalds) and
Abdullah Khan (with a link to a very useful explanation by Tower).

## Further reading

Perhaps this was not enough? Have a look at:

[SVN to GIT Cheatsheet](https://wiki.freepascal.org/SVN_to_GIT_Cheatsheet)

Or have a look at the very clear and nice
[Atlassian tutorials](https://www.atlassian.com/git/tutorials).
