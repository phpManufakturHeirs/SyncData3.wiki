SyncData3 uses the [SwiftMailer](http://www.swiftmailer.org/) for sending reports.

The settings for the email configuration are taken from the parent Content Management System and saved in the `.htaccess` protected file `/syncdata/config/swiftmailer.json`.

**Example:**

    {
      "SMTP_HOST": "smtp.domain.tld",
      "SMTP_PORT": 25,
      "SMTP_AUTH": true,
      "SMTP_USERNAME": "username@domain.tld",
      "SMTP_PASSWORD": "email_password",
      "SMTP_SECURITY": ""
    }

Adapt these settings to your needs.

If you are using SMTP encryption, please specify the used protocol at `SMTP_SECURITY`, allowed values are `ssl` or `tls`.
 
Next step: [[syncdata.json]]
