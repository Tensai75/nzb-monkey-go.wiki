This section should be properly configured if `SYNOLOGYDLS` is set as the target in the section `[GENERAL]`.

## host
**Default: `host = "localhost"`**

Defines the host or domain name or the IP address of the Synology NAS on which the instance of Synology Downloadstation is installed.

## port
**Default: `port = 5000`**

Defines the port number under which the instance of Synology Downloadstation is accessible on the Synology NAS specified by `host`.

## ssl
**Default: `ssl = false`**

Defines whether secure SSL connection (https) should be used to connect to Synology Downloadstation or not.

The possible values are:

- **`true`**

  A secure SSL connection (https) will be used to connect to Synology Downloadstation.

- **`false`**

  A normal insecure http connection will be used to connect to Synology Downloadstation.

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

Defines the username required to access Synology Downloadstation.

**Note:** This user needs to have sufficient rights to access Synology Downloadstation. 2FA is not supported.

## pass
**Default: `basicauth_password = ""`**

Defines the password required to access Synology Downloadstation.

## basepath
**Default: `basepath = ""`**

Only required if Synology Downloadstation is behind a reverse proxy. Defines the base path required to access Synology Downloadstation.
