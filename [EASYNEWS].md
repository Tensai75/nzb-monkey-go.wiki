This section defines the settings for Easynews search engine.

The Easynews search engine must be activated in the `[SEARCHENGINES]` by giving `easynews` a priority number between 1-9.

The Easynews search engine only works if the proper login details for an Easynews account are specified.

## username
**Default: `username = ""`**

Defines the username of your Easynews account.

## password
**Default: `password = ""`**

Defines the password of your Easynews account.

## subject_search_only
**Default: `subject_search_only = false`**

Defines whether keyword search or subject search will be used. If set to `true`, only the subjects will be searched which might get less false results but will not find obfuscated uploads.

## oldest_result
**Default: `oldest_result = false`**

Defines whether newest or oldest result will be used. If set to `true`, the oldest result will be used instead of the newest one.