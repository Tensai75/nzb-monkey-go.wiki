This section should be properly configured if `NZBGET` is set as the target in the section `[GENERAL]`.

## host
**Default: `host = "localhost"`**

Defines the host or domain name or the IP address of the computer on which the instance of NZBGet is installed.

## port
**Default: `port = 6789`**

Defines the port number under which the instance of NZBGet is accessible on the computer specified by `host`.

## ssl
**Default: `ssl = false`**

Defines whether secure SSL connection (https) should be used to connect to NZBGet or not.

The possible values are:

- **`true`**

  A secure SSL connection (https) will be used to connect to SABnzbd.

- **`false`**

  A normal insecure http connection will be used to connect to SABnzbd.

## skip_check
**Default: `skip_check = false`**

Defines whether SSL connections should be checked for valid SSL certificates or not if `ssl` is set to `true`. Skipping the validity check of SSL certificates may be required when using self-signed certificates.

The possible values are:

- **`true`**

  Skip the validity check of SSL certificates (invalid SSL certificates will be accepted).

- **`false`**

  Check the validity of SSL certificates (invalid SSL certificates will be rejected and the program will fail with an error).

## user
**Default: `user = ""`**

Defines the username required to access NZBGet.

## pass
**Default: `basicauth_password = ""`**

Defines the password required to access NZBGet.

## basepath
**Default: `basepath = ""`**

Only required if NZBGet is behind a reverse proxy. Defines the base path required to access NZBGet.

## category = ""
**Default: `category = ""`**

Defines a default category to be used for NZBGet.

**Note:** If `[GENERAL]` -> `categorize` is set to `on` or `manual` the default category will only be used if no category has been set in the automatic or manual categorizing step.

## addpaused = false
**Default: `addpaused = false`**

Defines whether the nzb file is added to the NZBGet download queue as 'paused' or not.

The possible values are:

- **`true`**

  The nzb file is added to the NZBGet download queue as 'paused' and requires the user to manually start the download in NZBGet.

- **`false`**

  The nzb file is added to NZBGet download queue normally and NZBGet will start the download without any further user interaction.
