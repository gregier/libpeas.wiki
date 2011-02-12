<br/>
# Before 1.0:
  - Padding (DONE)
  - Add engine to constructors (PATCH)
  - Explicit loader enabling (DONE)
  - GError for loading (DONE)
  - Show error if (un)loading plugin failed (DONE)
  - Show dialog when disabling a plugin (PATCH)
  - Possibly the [[GJS Plugin Loader]] (PATCH)

# Unknown:
  - ["Use objects instead of array copies in Seed loader"](https://bugzilla.gnome.org/show_bug.cgi?id=626216)
  - [[IAge]] - this is very tricky
  - Support for plugins that are meant to be used by other plugins (i.e. libpeas plugins)
  - Support for plugins that should not be shown in the manager and builtin plugins need to be shown
  - [[Interpreter and Console]] (requires libpeas plugins)
  - Allow plugins to have a version
  - Allow plugins to depend on plugins of a specific version