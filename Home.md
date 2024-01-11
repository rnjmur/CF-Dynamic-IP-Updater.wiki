Welcome to the CF-Dynamic-IP-Updater wiki!

Cloudflare Dynamic IP Automatic Updater

This program will monitor your current IP and compare it to the IP of your CloudFlare DNS.  If different the IPs in CloudFlare will be updated.

It is recommended to set the main program permissions to 'chmod 750' to prevent unauthorized users from running the command and possibly getting your Cloudflare API Token.  
You should also set any configuration files (ex. cfauth.ini) permissions to 'chmod 600' or 'chmod 640' to prevent unauthorized users from viewing the file and possibly acquiring your Cloudflare API Token.