<!-- Otherwise "1.0:" is not shown in preview -->
<br/>

# 1.0:
  - Padding (DONE)
  - Explicit loader enabling (DONE)
  - GError for loading (DONE)
  - Show error if loading plugin fails (DONE)
  - Add engine to constructors and allow multiple engines (DONE)
  - Lazy load plugin loaders (DONE)
  - Drop peas_plugin_info_get_keys() (DONE)
  - Add dialog to warn user that plugin is depended on when unloading (DONE)
  - Add Vala plugin to the demo? (DONE)
  - Support for plugins that should not be shown in the manager and builtin plugins need to be shown (DONE)
  - Valgrind suppression file for tests (DONE)
  - Fix Seed to past tests (PATCH)
  - ["Python module loader overrides/blocks application signal handlers"](https://bugzilla.gnome.org/show_bug.cgi?id=628698)

# 1.1:
  - [[GJS Plugin Loader]] (PATCH)
  - Import the C plugin loader into libpeas (PATCH import-c-loader(2))
  - Allow plugins to depend on plugins of a specific version (PATCH)
  - [[IAge]] - this is very tricky (PATCH)

# Future:
  - [[Interpreter and Console]]
  - ["Use objects instead of array copies in Seed loader"](https://bugzilla.gnome.org/show_bug.cgi?id=626216)
  - Revamp the plugin manager
  - Mx version of libpeas-gtk