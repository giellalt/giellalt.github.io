# Resolving Git conflicts using Tower

> **Work in progress:** screenshots and more detailed instructions will be added.

See also [the overview of all Git documentation](GitOverview.md).

## Prerequisites

You need a merge tool that Tower knows about:

### macOS

- install Xcode
- make sure that the command line tools are installed and activated in Xcode:
  go to **Preferences > Locations**, and check that **Command Line Tools** is set to your installed Xcode version
- select **FileMerge** as the merge tool in **Tower > Settings > Git Config**:

![Tower Preferences Merge tool](images/TowerPrefsFileMerge.png)

### Windows

- install one of the supported tools, see [this list](https://www.git-tower.com/help/guides/integration/diff-tools/windows)
- select the installed tool in **Preferences > Git Config**

## Resolving the conflict

- what does a conflict look like in Tower? _(to be written)_
- what do you do? All the steps in Tower _(to be written)_
- click both versions, and then **Merge file in "Tool name"**:

![Merge using FileMerge](images/TowerConflictMerge.png)

- the actual conflict resolution is done in [FileMerge](../tools/FileMerge.md) or a similar tool
- close the file in FileMerge (or the tool you use)
- go back to Tower
- commit the changes (i.e. the resolved conflict)

Voilà!
