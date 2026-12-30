# Crablet for Orca

Gives each workspace in [Orca](https://orca.dev) its own sandbox in the cloud. You can pause it, resume it, and start new workspaces from a copy of a sandbox where your project already runs.

## Set it up

1. Install the [`crablet` command](https://docs.crablet.dev/sdks/cli) and sign in with `crablet login`.
2. Run `crablet orca setup` in the folder of your repository. It lets Orca connect to your sandboxes over SSH, and gets a sandbox ready with you that has the repository and your agent. New workspaces are copies of it.
3. In Orca, turn on **Cloud VM** under **Settings → Experimental**.
4. Open [Crablet in Orca's plugin directory](https://orca.dev/plugins/crablethq/orca-plugin), choose **Open in Orca**, and install it. Or add `https://github.com/crablethq/orca-plugin` under **Plugins → Add plugin → From a Git URL**.

Then create a workspace for a repository on GitHub. Open the menu with your computer's name under the text box, and choose **Per-Workspace Environment → Crablet**. If there is no such menu, look under **Settings → Experimental → Cloud VM**: Crablet is in the list of recipes there once the plugin is on.

Orca opens the first agent of a workspace in a terminal. To chat with it instead, right-click there and choose **Continue in Chat**.

[Run coding agents side by side](https://docs.crablet.dev/guides/coding-agents#use-it-from-orca) says more.

## What it does

The plugin has no code. Its recipe runs `crablet orca create`, `suspend`, `resume` and `destroy` on your computer, with your own sign-in.
