This is my **personal** roadmap for libpeas.

# 1.2:
  * Commited:
    - [[GJS Plugin Loader]]
    - [test][google.com]
    - ["Use objects instead of array copies in Seed loader"](https://bugzilla.gnome.org/show_bug.cgi?id=626216)

  * Patch Ready:
    - Import the C plugin loader into libpeas (import-c-loader{,2})
    - Allow plugins to depend on plugins of a specific version
    - [[IAge]] - this is very tricky


# Future:
  - [[Plugin Store]] - My GSoC Project
  - [[Interpreter and Console]]
  - Revamp the plugin manager
  - Mx version of libpeas-gtk
  - ["Python module loader overrides/blocks application signal handlers"](https://bugzilla.gnome.org/show_bug.cgi?id=628698)


# Old
  * 1.0: (All Commited)
    - Add padding to classes for ABI
    - Explicit loader enabling
    - GError for loading plugin failures
    - Show error if loading plugin fails
    - Add engine to constructors and allow multiple engines
    - Lazy load plugin loaders
    - Drop peas_plugin_info_get_keys()
    - Add dialog to warn user that plugin is depended on when unloading
    - Add Vala plugin to the demo?
    - Support for plugins that should not be shown in the manager and builtin plugins need to be shown
    - Add a Valgrind suppression file for tests
    - Fix the Seed plugin loader so the tests pass