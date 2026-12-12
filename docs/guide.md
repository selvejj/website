# Usage Guide

This guide uses the term IntelliJ to refer to the IDE. Selvejj works with most JetBrains IDEs, like PyCharm, CLion, and
others. The same instructions will apply to them all.

Screenshots on this page are from IntelliJ IDEA.

## Supported features

1. **jj-native commit log**: view diverging heads, Change IDs with shortest unique prefixes, bookmarks, `@` / `conflict` badges, toggleable highlighters (working copy, conflicts, dimmed immutable history), and per-parent diffs for merge commits.
2. **Everyday Jujutsu actions in the log**: `edit`, `new` (including merge commits), non-modal `describe` (`F2`) for single or multiple commits with live diff, interactive `split`, and `abandon` — all with one-click Undo via `jj op restore`.
3. **Interactive commit splitting**: two-pane Split Commit dialog with whole-file and per-hunk moving, `--parallel` sibling support, plus file-tree quick actions.
4. **Working copy commits & rollback**: create new commits from whole files or selected hunks, view working-copy diffs, and rollback changes via `jj restore`.
5. **Annotate (blame)**: view author, date, and Change ID in the editor gutter.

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

`View -> Tool Window -> Jujutsu` opens IntelliJ's VCS Log enriched with Jujutsu's visual language:

* **Change ID column**: shown by default in monospace with Jujutsu's shortest unique prefix accented, SpeedSearch support, and an amber warning icon + `??` marker for divergent changes.
* **jj-native labels and refs**: the working copy is marked with `@`, conflicted commits show a red `conflict` pill, and empty or undescribed changes use `(empty)` and `(no description set)` formatting just like `jj log`.
* **Toggleable highlighters**: highlight the working copy (`@`), conflicted commits, and dim immutable history so active mutable work stands out cleanly from immutable bedrock.
* **Merge commit diffs**: selecting a merge commit displays per-parent diffs in the changed-files pane.

![Commit log](screenshots/vcs-log-view.png)

Clicking on a commit shows its details and changed files. Double-clicking on a file opens the diff.

![Viewing changes from a specific commit](screenshots/vcs-log-diff.png)

### Copying Change ID

The default "Copy Revision Number" action will copy the **commit** ID. When using jj, in most cases you are interested in the **change** ID. Use the "Copy Change ID" action in the log view to copy that.

![Copying a change ID](screenshots/vcs-copy-change.png)

### Commit log actions

Right-clicking one or more commits in the Jujutsu log opens a context menu with common Jujutsu operations. Every mutating action runs in the background and shows a notification with one-click **Undo** (backed by `jj op restore`):

* **Edit** — switch the working copy (`@`) to the selected mutable commit (`jj edit`).
* **New Change Here / New Merge Change** — create a new empty change on top of a single selected commit, or select two or more commits to create a merge commit with all of them as parents (`jj new`).
* **Describe...** (`F2`) — edit commit descriptions in a non-modal workflow with live diffs (`jj describe`).
* **Split Commit...** — open the interactive two-pane split dialog (`jj split`).
* **Abandon** — abandon one or more selected mutable commits (`jj abandon`).

![Commit log context menu actions](screenshots/vcs-log-actions.png)

### Describing commits

Pressing `F2` or selecting **Describe...** opens a non-modal Describe dialog tailored to Jujutsu:

* **Full commit editor**: uses IntelliJ's Commit Message editor with 50/72-character guides, spellcheck, message history, diff-aware completion, and a live subject-length meter.
* **Live diff and context**: displays the commit's changed files and an inline diff preview (collapsing into a slim bar for empty changes), along with the shortest-prefix Change ID, `@` / bookmark / conflict / divergent badges, and parent/child title breadcrumbs.
* **Single or multiple commits**: select multiple commits in the log to step through and describe them in order, or toggle bulk mode to apply the same message to all selected commits — with atomic Undo via `jj op restore`.

### Splitting a commit

Selecting **Split Commit...** from the log context menu opens an interactive two-pane dialog to divide a commit into **First Commit (Earlier)** on the left and **Second Commit (Remainder)** on the right:

* **Independent commit messages**: write descriptions for both commits in the text areas at the top.
* **Whole-file or per-hunk control**: move entire files between commits with `→` / `←` (or **Move All**), or move individual hunks by clicking a hunk's gutter icon directly in either synchronized diff pane. Partially split files are marked `(partial)`.
* **Flexible layout**: use **Swap Commits** to flip the two sides, or check **Parallel siblings (`--parallel`)** to create the two commits as parallel siblings instead of parent and child.

Click **Split** to apply (with one-click Undo via `jj op restore`).

![Splitting a commit](screenshots/vcs-split-commit.png)

You can also split directly from the log's changed-files tree by right-clicking selected files or directories:

* **Move to New Change After** — immediately extracts the selected files into a new child change inserted right after the commit.
* **Split Selected Files into New Commit...** — opens the Split Commit dialog with the selected files pre-populated in the first commit.

## Creating commits

Selvejj identifies itself as a DVCS and so will use the non-modal Commit tool window by default.

![Committing changes](screenshots/vcs-commit.png)

You can commit an entire file by selecting its checkbox. Committing hunks is also supported: open the diff view for the file and select the hunks/lines you want to commit.

### Rolling back changes

IntelliJ's standard **Rollback** action (`Ctrl+Alt+Z` / `Cmd+Opt+Z`, or from the Commit tool window) is backed by `jj restore`. It reverts modified files, recreates deleted files, removes newly added files, and undoes moves/renames.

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