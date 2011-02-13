<!-- Otherwise "Before 1.0:" is not shown in preview -->
<br/>

# Before 1.0:
  - Padding (DONE)
  - Explicit loader enabling (DONE)
  - GError for loading (DONE)
  - Show error if loading plugin fails (DONE)
  - Add engine to constructors and allow multiple engines (PATCH multiple-engines)
  - Possibly the [[GJS Plugin Loader]] (PATCH)
  - Lazy load plugin loaders (PATCH small-fixes)
  - Add dialog to warn user that plugin is depended on when unloading (PATCH disable-dialog)
  - [[Replace peas_plugin_info_get_keys()]]? (PATCH)
  - Add Vala plugin to the demo?
  - ["Python module loader overrides/blocks application signal handlers"](https://bugzilla.gnome.org/show_bug.cgi?id=628698)

# Future:
  - [[IAge]] - this is very tricky (PATCH)
  - Allow plugins to depend on plugins of a specific version (PATCH)
  - Support for plugins that are meant to be used by other plugins, i.e. libpeas plugins, (PATCH small-fixes + iage-with-interface(s))
  - Support for plugins that should not be shown in the manager and builtin plugins need to be shown (PATCH small-fixes)
  - Import the C plugin loader into libpeas (probably requires hidden plugins)
  - [[Interpreter and Console]] (requires libpeas plugins)
  - ["Use objects instead of array copies in Seed loader"](https://bugzilla.gnome.org/show_bug.cgi?id=626216)
  - Revamp the plugin manager
  - Mx version of libpeas-gtk