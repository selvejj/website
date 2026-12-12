# Selvejj

Selvejj brings the powerful features of the [Jujutsu Version Control System](https://jj-vcs.github.io/jj/latest/) to
JetBrains IDEs (IntelliJ, PyCharm, and
others). It hooks into native VCS integration so you can keep using the same interface as with Git.

Selvejj treats `jj` repositories as first-class. Co-located Git repositories are supported, though not required.

**Selvejj is currently in pre-release and far from feature complete.**

## Download

The plugin is [available on the JetBrains Marketplace](https://plugins.jetbrains.com/plugin/28081-selvejj).

The best way to install it is to use the IDE's built-in plugin manager and search for Selvejj.
Go to Settings > Plugins > Marketplace and search for Selvejj.

### Development channel

To try newer features before a tagged release, you can subscribe to the `development` release channel:

1. Open the IDE **Settings** and go to **Plugins**.
2. Click the gear icon (⚙) at the top of the Plugins panel and select **Manage Plugin Repositories...**.
3. Click **+** and enter:

    ```
    https://plugins.jetbrains.com/plugins/development/28081
    ```

4. Click **OK** to save.
5. In the **Marketplace** tab, search for **Selvejj** to install (or update from the **Installed** tab).

See the [JetBrains documentation on custom release channels](https://plugins.jetbrains.com/docs/marketplace/custom-release-channels.html) for more details.

## Current features

* **Commit log**: A jj-native VCS Log with Change IDs (shortest unique prefixes), `@` and `conflict` badges, remote-grouped bookmarks, dimmed immutable history, and per-parent merge diffs.
* **History editing**: Edit, describe single or multiple commits (with live diff), create new changes (including merge commits), and abandon directly from the log — all with one-click Undo via `jj op restore`.
* **Working copy**: Commit entire files or selected hunks from the Commit tool window, inspect diffs, and roll back changes via `jj restore`.
* **Editor integration**: Gutter annotations (blame) with Change IDs, automatic `.jj` state refresh, and co-located Git repository support.
* **Interactive commit splitting**: A two-pane split UI with live synchronized diffs — write independent commit messages for both sides, move whole files or click gutter icons to move individual hunks, swap sides, or create `--parallel` siblings. Also includes file-tree shortcuts to split selected files or extract them into a new change right after the commit.

## Design goals

* **Fast on large repositories**: Performance is a first-class priority — for example, the commit log is several times faster than the "Jujutsu VCS Integration" plugin.
* **IDE-native where it fits**: Stick to JetBrains' built-in VCS UI (log, commit window, diff viewer, annotations) wherever it maps naturally to Jujutsu, so existing muscle memory keeps working.
* **Purpose-built UI for what makes `jj` special**: Where Jujutsu offers workflows without a great Git-UI equivalent — like splitting a commit — invest in tailored, intuitive interfaces that make those operations feel effortless.
* **Built for stacked workflows**: Prioritize trunk-based development with stacks and megamerges over branch-heavy, pull-request-centric workflows.

## Planned features

* More history rewriting in the log — rebase, squash, absorb, amend
* Bookmark management
* Repository creation/import
* Multiple working copies
* Multiple `.jj` repositories per project