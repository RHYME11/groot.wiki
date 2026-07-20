# Optional Plugins

Groot can discover optional plugins that add actions to the Histomatic GUI. Plugin manifests are read at startup, but a plugin's shared library is not loaded until one of its actions is selected.

## Configure Plugin Search Paths

Groot searches for `.plugin` manifest files in this order:

1. Directories in `GROOT_PLUGIN_PATH`, separated by colons.
2. `$HOME/.local/lib/groot/plugins`.
3. `$GSYS/lib/groot/plugins`.

For example:

```bash
export GROOT_PLUGIN_PATH="$HOME/my-plugins:/opt/groot/plugins"
```

## Plugin Manifests

Manifests use ROOT `TEnv` syntax. A minimal manifest for plugin API version 4 is:

```text
Plugin.Id: example
Plugin.Name: Example Plugin
Plugin.Version: 1.0.0
Plugin.ApiVersion: 4
Plugin.Library: libExamplePlugin.so
Plugin.Action.Count: 1
Plugin.Action.0.Id: example.run
Plugin.Action.0.Label: Run example
Plugin.Action.0.Tooltip: Run the example plugin action
```

Plugin IDs and action IDs must be unique. Groot reports malformed manifests, missing libraries or entry points, duplicate identifiers, and incompatible API versions without terminating the application.

## Use Plugin Actions

Each action from a valid manifest appears as a button in the Histomatic GUI. The manifest label becomes the button text, and an optional tooltip is displayed when the pointer rests over the button.

Selecting the button loads the corresponding shared library on first use and runs the action with the current canvas, pad, selected object, and target object. Discovering a manifest alone does not load its library.

## Interactive Sessions

Plugin API version 4 supports application-overlay sessions for interactive tools. A session owns one pad and one target; Groot rejects another session that tries to use the same pad or target while the first session is active.

ROOT handles native canvas interaction before the active plugin observes a normalized event. While a session is active, Groot-specific hot keys, marker handling, and cursor policy are suspended for its pad. ROOT cursor and drag feedback continue to work, and the session closes when its owner canvas closes.

## Histogram Cleanup

When the `n` histogram cleanup command runs, each already loaded plugin receives the current histogram context and may remove its own ROOT drawing artifacts. Cleanup does not load plugins that have not yet been used. A cleanup failure is reported without preventing the remaining loaded plugins from cleaning their artifacts.

## Build Integration

External plugins compile against the public headers under `include/Plugin` and link to Groot's `GPLUGIN` library in the Groot build tree.
