SyncData3 uses the [Doctrine Database Abstraction Layer (DBAL)](http://docs.doctrine-project.org/projects/doctrine-dbal/en/latest/index.html) for accessing the database.

The settings are automatically taken from the parent Content Management System, therefore you will not prompted for any information. The settings are written into the `.htaccess` protected JSON file `/syncdata/config/doctrine.json`.

**Example:**

    {
      "DB_TYPE": "mysql",
      "DB_HOST": "localhost",
      "DB_PORT": "3306",
      "DB_USERNAME": "database_username",
      "DB_PASSWORD": "database_password",
      "DB_NAME": "database_name",
      "TABLE_PREFIX": "lep_"
    }

Just leave this file as-is, but remember to update the "DB_PASSWORD" in case you've changed it.

Next step: [[swiftmailer.json]]
