The `.htaccess` protected SyncData3 configuration file `/syncdata/configuration/syncdata.json` will be generated with default settings at the installation process.

You can fit the behaviour of SyncData3 to your needs, just edit the [JSON](http://www.json.org/) file with any Editor *(see sample of `syncdata.json` below)*.

The configuration file contains different sections:

* `CMS` - settings of the parent Content Management System
* `email` - if you don't want SyncData3 sending emails set `"active":false`; use this setting if a SyncData client is installed locally and can not send emails
* `monolog` - the logger used by SyncData3. You find the `.htaccess` protected protocol in `/syncdata/logfile/syncdata.log`. If any error occurs, SyncData will also send an email (if enabled) to the specified address. `"level":400` will send messages at any error, `"level":100` will send also debug information (many reports!)
* `general` - general settings of SyncData3. The `client_id` is a unique identifier for each SyncData installation. Increase the `memory_limit` and/or `execution_time` if SyncData3 is running out of memory or execution time.
* `security` - **should be always active**. The `key` protect SyncData3 from abuse, at the most commands you must also specify the `key` as parameter, i.e. `http://domain.tld/syncdata/update?key=abc123de45` 

The keys below the sections `backup` and `restore` are identical:

* `settings` - general settings; `replace_table_prefix`, `add_if_not_exists` and `replace_cms_url` always be `true` in most cases
* `files`- specify a list of filenames that are to be ignored **in each directory**
* `directories` - specify top level directories to be ignored and subdirectories (hits each directory).
* `tables` - specify a list of table names to be ignored. **Important**: specify the table names **without** the table prefix!  

Sample `syncdata.json`:

    {
      "CMS": {
        "CMS_SERVER_EMAIL": "webmaster@yourdomain.tld",
        "CMS_SERVER_NAME": "SyncData Server",
        "CMS_TYPE": "WebsiteBaker",
        "CMS_VERSION": "2.8.3",
        "CMS_MEDIA_DIRECTORY": "\/media",
        "CMS_PAGES_DIRECTORY": "\/pages",
        "CMS_URL": "http:\/\/yourdomain.tld",
        "CMS_PATH": "\/var\/www\/vhosts\/yourdomain.tld\/httpdocs",
        "INSTALLATION_NAME": ""
      },
      "email": {
        "active": true
      },
      "monolog": {
        "email": {
          "active": true,
          "level": 400,
          "to": "webmaster@yourdomain.tld",
          "subject": "SyncData Alert"
        }
      },
      "general": {
        "client_id": "ummspw5f7",
        "memory_limit": "512M",
        "max_execution_time": "300",
        "time_zone": "Europe\/Berlin"
      },
      "security": {
        "active": true,
        "key": "f8hQ2AKRF"
      },
      "backup": {
        "settings": {
          "replace_table_prefix": true,
          "add_if_not_exists": true,
          "replace_cms_url": true
        },
        "files": {
          "ignore": [
            ".buildpath",
            ".project",
            "desktop.ini"
          ]
        },
        "directories": {
          "ignore": {
            "directory": [
              "temp",
              "syncdata",
              "kit2",
              "nbproject"
            ],
            "subdirectory": [
              ".git"
            ]
          }
        },
        "tables": {
          "ignore": {
            "table": [
              
            ],
            "sub_prefix": [
              "kit2_",
              "syncdata_",
              "mod_kit_"
            ]
          }
        }
      },
      "restore": {
        "settings": {
          "replace_table_prefix": true,
          "replace_cms_url": true,
          "ignore_cms_config": true
        },
        "files": {
          "ignore": [
            ".buildpath",
            ".project",
            "desktop.ini"
          ]
        },
        "directories": {
          "ignore": {
            "directory": [
              "temp",
              "syncdata",
              "kit2",
              "nbproject"
            ],
            "subdirectory": [
              ".git"
            ]
          }
        },
        "tables": {
          "ignore": {
            "table": [
              
            ],
            "sub_prefix": [
              "kit2_",
              "syncdata_"
            ]
          }
        }
      }
    }

Next step: [[INSTALLATION_NAME]]
