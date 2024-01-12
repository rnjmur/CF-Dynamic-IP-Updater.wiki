Welcome to the CF-Dynamic-IP-Updater wiki!

Cloudflare DNS Dynamic IP Automatic Updater

This program will monitor your current IP and compare it to the IP of your CloudFlare DNS.  If the host running the program has a different IP than the IPs in CloudFlare then the Cloudflare DNS records will be updated.

It is recommended to set the main program permissions to 'chmod 750' to prevent unauthorized users from running the command and possibly getting your Cloudflare API Token.  
You should also set any configuration files (ex. cfauth.ini) permissions to 'chmod 600' or 'chmod 640' to prevent unauthorized users from viewing the file and possibly acquiring your Cloudflare API Token.

If this program helps you out then I appreciate any donations!

PayPal: https://paypal.me/JMurley77?locale.x=en_US