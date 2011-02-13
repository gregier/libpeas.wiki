This is very tricky to handle correctly and be flexible.

<br/>

A patch that adds PeasIAge and basic support for it in the engine is available in the iage branch.

A patch that builds on the previous adds support for plugins with "Interface"s to the engine is available in the iage-with-interfaces branch.

<br/><br/>

# Issues:
### Applications may need to allow multiple IAges or have a minimum IAge:
Instead of just having an associated number be an IAge we could instead have it be a simple boxed type. This would allow us to have complex IAge requirements without cluttering the PeasEngine API.

```c
typedef struct _PeasIAge PeasIAge;

PeasIAge *peas_iage_new_with_maximum (gint      version);
PeasIAge *peas_iage_new_with_minimum (gint      version);
PeasIAge *peas_iage_new_with_allowed (gint      n_versions,
                                      gint      version,
                                      ...);

gboolean  peas_iage_check            (PeasIAge *iage,
                                      gint      version);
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
void peas_engine_set_iage         (PeasEngine  *engine,
                                   const gchar *interface,
                                   PeasIAge    *iage);
void peas_engine_set_default_iage (PeasEngine  *engine,
                                   PeasIAge    *iage);
```

<br/><br/>

```ini
# Another and I think better idea
[[Plugin]]
IAges=$interface_name=$iage;$interface_name = $iage;...
...
```