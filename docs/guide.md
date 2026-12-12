# Usage Guide

This guide uses the term IntelliJ to refer to the IDE. Selvejj works with most JetBrains IDEs, like PyCharm, CLion, and
others. The same instructions will apply to them all.

Screenshots on this page are from IntelliJ IDEA.

## Supported features

Given the very early stage of the project, only a small set of features are supported.

1. Ability to create new commits at the current parent of the working copy, including commits containing selected hunks.
2. Ability to view the commit log and diffs from the commit log, including Change IDs, bookmarks, and diverging heads.
3. Common Jujutsu actions directly from the commit log (`edit`, `new`, `describe`, `split`, `abandon`).
4. View diffs of the current working copy.

## Limitations

* Only single repository projects are supported. If you have a project with multiple subdirectories, each with a jj
  repo, the behavior has not been tested.

## Settings dialog

Open the IDE settings dialog and select **Selvejj**. Selvejj's settings are available under `Settings -> Selvejj` (on macOS, `IntelliJ IDEA -> Settings -> Selvejj`).

The **Path to jj** field selects the `jj` executable used for Jujutsu operations. Leave it empty to use `jj` from your `PATH`, or enter the full path to a specific executable. A file chooser is available beside the field. Click **Apply** or **OK** to save changes.

## Opening a project

Selvejj currently has some limitations. Creating a new project with jj as the VCS is not supported. You must first
create/import the project into IntelliJ.

* `File -> New -> Project from Existing Sources` - use this if you already have a project using jj, and it is not already opened in IntelliJ. You can also use this to clone a Git repository using jj.
* `File -> New -> Project` - use this if you want to create a brand-new project.

Once you have imported the project, IntelliJ should automatically detect the repo and show the VCS as Jujutsu.

![Project identified as using Jujutsu](screenshots/vcs-identifier-tooltip.png)

### Co-located repositories

Co-located repositories (containing both `.git` and `.jj`) are supported. Because IntelliJ may detect a co-located repository as Git by default, you can set the VCS on a per-project-root basis:

1. Open `Settings -> Version Control -> Directory Mappings` (on macOS, `IntelliJ IDEA -> Settings -> Version Control -> Directory Mappings`, or press `Ctrl+Alt+S` / `Cmd+,`).
2. Locate the row for the project root or directory you want to configure (if no subdirectories have been added, this is `<Project>`).
3. Click the **VCS** column for that row and select **Jujutsu** from the list.
4. Click **Apply** or **OK** to save the mapping.

See the [IntelliJ IDEA documentation on changing VCS associations](https://www.jetbrains.com/help/idea/associating-a-directory-with-a-specific-version-control-system.html#select_VCS) for more details.

![Project Directory Mappings identifying Jujutsu](screenshots/vcs-directory-mappings.png)

## Viewing the commit log

`View -> Tool Window -> Jujutsu` will show the commit log, including diverging heads, bookmarks, the `@` working-copy indicator, and a Change ID column with shortest unique prefixes highlighted.

![Commit log](screenshots/vcs-log-view.png)

Clicking on a commit will show the details and changed files. Double-clicking on a file will show the diff.

![Viewing changes from a specific commit](screenshots/vcs-log-diff.png)

### Copying Change ID

The default "Copy Revision Number" action will copy the **commit** ID. When using jj, in most cases you are interested in the **change** ID. Use the "Copy Change ID" action in the log view to copy that.

![Copying a change ID](screenshots/vcs-copy-change.png)

### Commit log actions

Right-clicking a commit in the Jujutsu log opens a context menu with common Jujutsu operations:

* **Edit** — switch the working copy to the selected commit (`jj edit`).
* **New Change Here** — create a new empty change on top of the selected commit (`jj new`).
* **Describe...** (`F2`) — edit the commit description (`jj describe`).
* **Split Commit...** — interactively split the commit into two commits (`jj split`).
* **Abandon** — abandon the selected commit (`jj abandon`).

![Commit log context menu actions](screenshots/vcs-log-actions.png)

### Splitting a commit

Selecting **Split Commit...** from the log context menu opens a two-pane dialog to split a commit into **First Commit (Earlier)** on the left and **Second Commit (Remainder)** on the right.

* Enter commit descriptions for each side in the text areas at the top.
* Move whole files between commits using the `→` / `←` buttons (or **Move All**).
* Move individual hunks by clicking a hunk's gutter icon in either diff pane; partially split files are marked `(partial)`.
* Use **Swap Commits** to swap the two sides, or check **Parallel siblings (`--parallel`)** to create the two commits as siblings instead of parent and child.

Click **Split** to apply the split.

![Splitting a commit](screenshots/vcs-split-commit.png)

## Creating commits

Selvejj identifies itself as a DVCS and so will use the non-modal Commit tool window by default.

![Committing changes](screenshots/vcs-commit.png)

You can commit an entire file by selecting its checkbox. Committing hunks is also supported: open the diff view for the file and select the hunks/lines you want to commit.

## Annotate a file

You can annotate (blame) a file by right-clicking in the gutter (on the line numbers) and selecting "Annotate".

![Annotate view](screenshots/vcs-annotate-view.png)

The view shows the author, date and Change ID by default. The "Revision number" (commit ID) can be shown via the View context menu.

The extension also adds a "Copy Change ID" action to the context menu. This should be preferred over "Copy Revision Number". Unfortunately, there is no way to move this action higher up in the context menu.

!!! info
    The Annotate view cannot follow a file across renames.

## Refreshing IDE state

Selvejj monitors the `.jj` directory for changes and will refresh the commit log if you make changes via the CLI or other
tools. The commit window may not always update. Use the refresh button to force a refresh.

Note that, similar to the IDE default of treating `.git` and other VCS directories as ignored folders, Selvejj will add
`.jj` to the list of ignored folders.
This is a global IDE setting.