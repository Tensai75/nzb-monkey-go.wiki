This section defines the settings for the included direct search engine.

The direct search engine must be activated in the `[SEARCHENGINES]` by giving `directsearch` a priority number between 1-9.

Because direct search takes the longest it is suggested to use it as the last search engine.

The direct search only works if the `-g` (groups) and `-d` (date) parameter are provided within the nzblnk.


## host
**Default: `host = "news-eu.newshosting.com"`**

Defines the domain name or IP address of the NNTP server of your usenet account.

## port
**Default: `port = 119`**

Defines the port number to access the NNTP server of your usenet account.

## ssl
**Default: `ssl = false`**

Defines whether secure SSL connection should be used to connect to the NNTP server of your usenet account.

The possible values are:

- **`true`**

  A secure SSL connection will be used to connect to the NNTP server of your usenet account.

- **`false`**

  A normal insecure connection will be used to connect to the NNTP server of your usenet account.

## username
**Default: `username = ""`**

Defines the username required to access the NNTP server of your usenet account.

## password
**Default: `password = ""`**

Defines the password required to access the NNTP server of your usenet account.

## connections
**Default: `connections = 20`**

Defines the number of connections to be used for concurrent overview requests.

For better speed, this value should be as high as possible without exceeding the maximum number of connections allowed by your Usenet provider.

## hours
**Default: `hours = 12`**

Defines the number of hours to search backward from the provided date.

If the date was provided as unix timestamp the search will go back to this amount of hours back from the provided timestamp.
If the date was provided in the format DD.MM.YYYY the whole day will be searched plus this amount of hours back to the previous day.

## forward_hours
**Default: `forward_hours = 12`**

Defines the number of hours to search forward from the provided date.

If the date was provided as unix timestamp the search will go forward to this amount of hours from the provided timestamp.
If the date was provided in the format DD.MM.YYYY the whole day will be searched plus this amount of hours of the next day.

## step
**Default: `step = 20000`**

Defines the number of articles to read per overview request.

This is, along with `connections`, the main parameter that influences the speed of the directsearch. If it is set too low, not all connections can be used and a message appears at the end of the directsearch indicating that the `step` parameter should be increased.
If it is set too high, you will have a high speed at the beginning, but this will drop rapidly towards the end, as only a few connections will be processing the remaining articles and it can take a very long time to complete the last one per cent.

## overview_timeout
**Default: `overview_timeout = 5`**

Defines the number of seconds after which an overview request is considered stalled.

## overview_retries
**Default: `overview_retries = 3`**

Defines the number of retry attempts when an overview request is stalled.

## skip
**Default: `skip = true`**

Defines whether direct search should be skipped when using `[NZBCheck]` -> `best_nzb` and a good nzb file has already been found.

Setting this to `true` avoids useless long searches.


The possible values are:

- **`true`**

  If `[NZBCheck]` -> `best_nzb` is set to `true`, direct search will nevertheless be skipped when an nzb file was already found with missing files and segments below the treshold defined by `[NZBCheck]` -> `max_missing_files` and `[NZBCheck]` -> `max_missing_segments_percent`.

- **`false`**

  Direct search will be performed in any case.

## first_group_only
**Default: `first_group_only = false`**

If multiple groups are specified, this parameter defines whether to skip searching in the additional groups if one group was already searched without errors.

The chance of getting different results in different groups is virtually zero, so setting this to `true` avoids unnecessarily long searches.


The possible values are:

- **`true`**

  The search in further groups is skipped if one group has already been searched without errors.

- **`false`**

  All specified groups will be searched.

## use_ansi_codes
**Default: `use_ansi_codes = true`**

This parameter defines whether ANSI codes are used to display the progress bar.

The use of ANSI codes ensures a smoother display and reduces flickering, but may not be supported by all terminals.


The possible values are:

- **`true`**

  ANSI codes are used to display the progress bar.

- **`false`**

  Standard control characters such as `\r` and `\l` are used to display the progress bar.

## show_counter
**Default: `show_counter = true`**

This parameter defines whether the message counter is displayed in the progress bar during the message scan.


The possible values are:

- **`true`**

  The message counter is displayed.

- **`false`**

  The message counter is not displayed.

## one_instance_only
**Default: `one_instance_only = true`**

This parameter defines whether the direct search is limited to one instance at a time.

Limiting the direct search to one instance at a time prevents ‘too many connections’ errors if multiple searches are started simultaneously.

This restriction is enforced by a lock file created in the operating system’s temporary folder.


The possible values are:

- **`true`**

  Only one instance of the direct search is allowed at a time.

- **`false`**

  No restriction.