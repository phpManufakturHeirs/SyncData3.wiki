Whenever you are synchronizing different local installations, i.e. the notebooks of your employees, they don't have a unique IP or an own URL. To identify these installations they can have an individual `INSTALLATION_NAME`, for example "Mike's notebook".

The `INSTALLATION_NAME` is also used by other WebsiteBaker or LEPTON CMS add-ons, like [toolConfirmationLog](https://github.com/hertsch/toolConfirmationLog). These add-ons expect that the `INSTALLATION_NAME` is defined in the `config.php` of the Content Management System:

    define("INSTALLATION_NAME", "Mike's notebook");

SyncData3 will check for the installation name at setup and write it to the `syncdata.json` file in the `CMS` section:

    "CMS": {
      "INSTALLATION_NAME": "Mike's notebook"
    }

You can edit and change the installation name in the `syncdata.json` configuration at any time. If it is not defined, it will not used.
