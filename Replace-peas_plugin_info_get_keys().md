peas_plugin_info_get_keys() is terrible API given that it can only hold strings and booleans.

The only use for it that Google can find is a [totem commit](http://git.gnome.org/browse/totem/commit/?id=c73bd203eed8b8d1cb45f8746a988d8cda0d408d) which removed the usage of it.

It should be replaced with peas_plugin_info_get_filename(), we already store the filename but don't allow access to it through the API. This would allow users to open the GKeyFile themselves and get the values they are interested in, have them be the correct type and have full access to the GKeyFile API instead of a basic GHashTable.

<br/>

A patch for this is available in the replace-get_keys branch.