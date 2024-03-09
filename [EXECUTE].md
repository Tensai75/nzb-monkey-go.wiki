This section should be properly configured if `EXECUTE` is set as the target in the section [GENERAL].

## passtofile
**Default: `passtofile = true`**

Defines whether the password, if provided in the nzblnk, should be added to the filename in double curly brackets when saving the nzb file.

The possible values are:

- **`true`**

  Will save the nzb file as `title{{password}}.nzb`.

  `title` and `password` are the values provided with the `t` and `p` parameter in the nzblnk. 

- **`false`**

  Will save the nzb file as `title.nzb`

  `title` is the value provided with the `t` parameter in the nzblnk.

**Note:** The password, if provided in the nzblnk, is added to the nzb file itself as a meta tag by default.

## passtoclipboard
**Default: `passtoclipboard = false`**

Defines whether the password, if provided in the nzblnk, should be copied to the clipboard after saving the nzb file.

The possible values are:

- **`true`**

  Will copy the password to the clipboard after saving the nzb file.

- **`false`**

  Will disable this function.

## nzbsavepath
**Default: `nzbsavepath = "./Downloads/nzb"`**

Defines the path where to save the nzb files.

It must be either an absolute path or a path relative to the user's home directory.

If the path does not exist the user will be prompted whether the path should be created or not. If the path cannot be created or is not accessible, the program will fail with an error.

## category_folder
**Default: `category_folder = false`**

New since v0.1.12

If activated and if categories are also activated and a category has been identified, the nzb files are saved in a correspondingly named category subfolder within the nzb file save path, e.g. `"./Downloads/nzb/movies/"` if the identified category name was `movies`.

If the path does not exist the user will be prompted whether the path should be created or not. If the path cannot be created or is not accessible, the program will fail with an error.

## dontexecute
**Default: `dontexecute = true`**

Defines whether the default program associated with the .nzb file extension should be executed after the nzb file has been saved.

The possible values are:

- **`true`**

  Will disable this function so nzb files are only downloaded.

- **`false`**

  Will execute the default program associated with the .nzb file extension.

## clean_up_enable
**Default: `clean_up_enable = false`**

Defines whether the downloaded nzb files should be deleted if older than the amount of days as set by `clean_up_max_age`.

The possible values are:

- **`true`**

  Will deleted the nzb files if older than the amount of days as set by `clean_up_max_age`.

- **`false`**

  Will disable this function so nzb files are never deleted.

## clean_up_max_age
**Default: `clean_up_max_age = 2`**

Defines after how many days the downloaded nzb files should be deleted if `clean_up_enable` is set to `true`.

