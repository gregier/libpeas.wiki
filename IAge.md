This is very tricky to handle correctly and be flexible.

# Issues:
### Applications may need to allow multiple IAges or have a minimum IAge:
Instead of just having an associated number be an IAge we could instead have it be a simple boxed type. This would allow us to have complex IAge requirements without cluttering the PeasEngine API.

```c
typedef struct _PeasIAge PeasIAge;

PeasIAge *peas_iage_new_with_minimum (const gchar *version);
PeasIAge *peas_iage_new_with_allowed (guint        n_versions,
                                      const gchar *version,
                                      ...);

gboolean  peas_iage_check            (PeasIAge    *iage,
                                      const gchar *version);
```

### Support Plugins that are not application plugins but general plugins, i.e. libpeas plugins
Give plugins an associated "parent" which is associated the IAge info and if a plugin is missing the "parent" that it would be the default parent (the application).
For example:

```ini
# This is a libpeas plugin
[[Plugin]]
IAge=1
Parent=libpeas
...
```
```ini
# This is a plugin with the default "parent"
[[Plugin]]
IAge=2
...
```

With the PeasEngine API of:
```c
void peas_engine_set_parent_iage         (PeasEngine  *engine,
                                          const gchar *parent,
                                          PeasIage    *iage);
void peas_engine_set_default_iage_parent (PeasEngine  *engine,
                                          const gchar *parent);
```