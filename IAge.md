This is very tricky to handle correctly and be flexible.

<br/>

A patch that adds PeasIAge and basic support for it in the engine is available in the iage branch.

<br/><br/>

# Issues:
### Applications may need to allow multiple IAges or have a minimum IAge:
Instead of just having an associated number be an IAge we could instead have it be a simple boxed type. This would allow us to have complex IAge requirements without cluttering the PeasEngine API.

```c
typedef struct _PeasIAge PeasIAge;

PeasIAge *peas_iage_new_with_maximum (const gchar *version);
PeasIAge *peas_iage_new_with_minimum (const gchar *version);
PeasIAge *peas_iage_new_with_allowed (const gchar *version,
                                      ...);

gboolean  peas_iage_check            (PeasIAge    *iage,
                                      const gchar *version);
```

### Support Plugins that are not application plugins but general plugins, i.e. libpeas plugins
Give plugins an "Interface" which is associated with the IAge info and if a plugin does not specify an "Interface" that it would be the default "Interface" (the application).
For example:

```ini
# This is a plugin with the "libpeas" "Interface"
[[Plugin]]
IAge=1
Interface=libpeas
...
```
```ini
# This is a plugin with the default "Interface"
[[Plugin]]
IAge=2
...
```

With the PeasEngine API of:
```c
void peas_engine_set_interface_age         (PeasEngine  *engine,
                                            const gchar *interface,
                                            PeasIage    *iage);
void peas_engine_set_default_age_interface (PeasEngine  *engine,
                                            const gchar *interface);
```