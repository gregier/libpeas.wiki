This is my **personal** roadmap for libpeas.

# 1.4:
  * Commited:
    - Implement multiple interfaces

  * Patch Ready:
    - Import the C plugin loader into libpeas (import-c-loader)
    - Allow plugins to depend on plugins of a specific version (dep-version)
    - Replacement for IAge (dep-version)
    - GSettings API (gsettings)


# Future:
  - [[Plugin Store]] - My GSoC Project (plugin-store store-xml)
  - [[Interpreter and Console]] (console)
  - Revamp the plugin manager (pm-about-in-window)
  - Mx/Clutter version of libpeas-gtk


# Old
  * 1.2:
    - GJS Plugin Loader
    - ["Use objects instead of array copies in Seed loader"](https://bugzilla.gnome.org/show_bug.cgi?id=626216)

  * 1.0:
    - Add padding to classes for ABI
    - Explicit loader enabling
    - GError for loading plugin failures
    - Show error if loading plugin fails
    - Add engine to constructors and allow multiple engines
    - Lazy load plugin loaders
    - Drop peas_plugin_info_get_keys()
    - Add dialog to warn user that plugin is depended on when unloading
    - Add Vala plugin to the demo
    - Support for plugins that should not be shown in the manager and builtin plugins need to be shown
    - Add a Valgrind suppression file for the tests
    - Fix the Seed plugin loader so the tests pass