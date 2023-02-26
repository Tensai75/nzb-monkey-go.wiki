This section defines how the nzb files are checked for completeness.

## skip_failed
**Default: `skip_failed = true`**

Defines whether incomplete nzb file will be ignored or not.

The possible values are:

- **`true`**

  Incomplete nzb files will be ignored. If no complete nzb files are found the program will fail with an error.

- **`false`**

  The first nzb file found is used, regardless of whether it is complete or not.

## max_missing_segments_percent
**Default: `max_missing_segments_percent = 1`**

Defines the maximum amount of missing segments allowed as a percentage. Nzb files with missing segments above this threshold are considered incomplete.

## max_missing_files
**Default: `max_missing_files = 1`**

Defines the maximum number of missing files allowed. Nzb files with missing files above this threshold are considered incomplete.

## best_nzb
**Default: `best_nzb = true`**

Defines whether all availabel search engines should be searched and the best/completest nzb file should be used or not.

The possible values are:

- **`true`**

  All available search engines are searched and the nzb file with the fewest missing files and segments is used. 

- **`false`**

  The search is aborted and the nzb file is used as soon as an nzb file is found whose missing files and segments are below the threshold set by `max_missing_files` and `max_missing_segments_percent`.
