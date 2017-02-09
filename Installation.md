**Don't try to install SyncData2 as an Add-on!**

If you do, you will receive an error message.

The installation of SyncData2 needs only a few steps:

* download the latest release from GitHub
* unzip the archive
* create a subfolder with name `syncdata` on your webserver; this folder must be located in the CMS installation folder (that is, where the `config.php` resides)
* copy the content of the directory `/?` (not the directory itself!) into the directory `/syncdata` at your webserver
* open the URL `http://www.<domain.tld>/syncdata` in your Browser

SyncData3 will now install, all needed information are gathered from the Content Management System.

You will receive an email from SyncData3 which contains a **key**. Please save this key, you will need it to authorize commands your are sending to SyncData3! The key will also be quoted on the installation result page.

## .htaccess ##

**Directory structure**

    <CMS_PATH>
        |-- config.php
        |-- modules
        |-- ... more subfolders of the CMS ...
        |-- **syncdata**
        |-- ... more subfolders of the CMS ...

**Please note**: At the moment, this will only work if the CMS is installed into the root directory of your website. (See above.) If your CMS is installed into a subdirectory (something like `http://www.<domain.tld>/wb/`), you will have to edit the `.htaccess` file located in the `syncdata` directory.

By default, the `.htaccess` looks like:

    <IfModule mod_rewrite.c>
        Options -MultiViews
        RewriteEngine On
        RewriteBase /syncdata
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteRule ^ bootstrap.php [L]
    </IfModule>

If your CMS is installed in a subdirectory, for example `/wb`, change the `RewriteBase` to

    RewriteBase /wb/syncdata