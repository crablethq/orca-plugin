# Crablet for Orca

Gives each workspace in [Orca](https://orca.dev) its own sandbox in the cloud. You can pause it, resume it, and start new workspaces from a copy of a sandbox where your project already runs.

## Set it up

1. Install the [`crablet` command](https://docs.crablet.dev/sdks/cli) and sign in with `crablet login`.
2. Run `crablet orca setup`. It lets Orca connect to your sandboxes over SSH.
3. In Orca, turn on **Cloud VM** under **Settings → Experimental**.
4. Open [Crablet in Orca's plugin directory](https://orca.dev/plugins/crablethq/orca-plugin), choose **Open in Orca**, and install it. Or add `https://github.com/crablethq/orca-plugin` under **Plugins → Add plugin → From a Git URL**.

Then create a workspace for a repository on GitHub. Open the menu with your computer's name under the text box, and choose **Per-Workspace Environment → Crablet**. If there is no such menu, look under **Settings → Experimental → Cloud VM**: Crablet is in the list of recipes there once the plugin is on.

To start workspaces from a copy of a sandbox, run this in the folder of the repository:

```bash
crablet orca setup --fork project
```

[Run coding agents side by side](https://docs.crablet.dev/guides/coding-agents#use-it-from-orca) says more.

## What it does

The plugin has no code. Its recipe runs `crablet orca create`, `suspend`, `resume` and `destroy` on your computer, with your own sign-in.
