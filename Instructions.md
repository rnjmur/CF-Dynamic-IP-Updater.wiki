Instructions:

To run the program you need:  
Python 3.8 or newer  
Python requests module
Cloudflare Global API Token

To install the requests module for python do the following:  
"pip install requests"

**Cloudflare Token:**  
To obtain an API Token from Cloudflare you must log into your account.  
Once logged into Cloudflare click the account dropdown at the top right of the page and select "My Profile".  
In My Profile on the Navigation bar on the left select "API Tokens".  
At the top of the page click the "Create Token" button in the API Tokens section.  
You will need to setup your API token.  There are several different ways to accomplish this but I recommend selecting the "Edit zone DNS" template and configuring your settings there.  I will be using this template for the rest of these instructions.  
In the Create Token page set following settings:  
* Permissions:  Zone - DNS - Edit (You must give this token Edit permissions!)
* Zone Resources:  Include - All zones  (You can set this to Specific Zone then specify which zone(s) if you wish to create separate tokens for each zone or if you only have certain zones that you need to be able to update)
* Client IP Address Filtering:  Leave Blank
* TTL:  Leave blank  (You can set a TTL if you want the tokens to automatically expire at a certain date)

Additional info about Cloudflare API Tokens can be found at [Cloudflare API Tokens](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/)

**Config File:**  
The cfauth.ini file contains the config used to access the CloudFlare API.  You can use other config files and specify them using the `-c:`filename or `--config:`filename switches  
Any configuration files (ex. cfauth.ini) permissions should be set to 'chmod 600' or 'chmod 640' to prevent unauthorized users from viewing the file and possibly acquiring your Cloudflare API Token.

The [global] section has the time_wait setting in seconds. This is used for the wait time between queries when running as a service or daemon.

The [mail] section is used for sending emails when the IP has been updated. This currently does not work.
The enable setting should be either N or Y and will enable sending emails or not.

The [whatismyip] section is for anyone using whatismyip.com for doing IP checks. It has only one setting that has an API Key for whatismyip.com. An API Key for whatismyip is not required for the tool to work, however whatismyip my rate limit requests after a certain number of requests are made within a certain period of time.

The zone sections [zone_1], [zone_2], ... [zone_10] stores the configuration settings for the zones you want to update.
The settings needed are:
zone_id - The Cloudflare zone's ID number
record_id - The zone's A record ID number
bearer_token - bearer_token is your API_Token which must be created from your CloudFlare Account. Your API token bust have edit permissions for the zone you want to udpate. Instructions on acquiring a Cloudflare token for your account can be found at: [Cloudflare API Tokens](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) or on the [Prerequisites](https://github.com/rnjmur/CF-Dynamic-IP-Updater/wiki/Prerequisites) page.
<New in V1.0> - a "custom_id" setting can be specified to modify the IPs contained in any DNS records that are not A records.

You should only have a [zone_X] section if it is being used. You can a maximum of 10 zones specified and the zone sections must be named [zone_X] where X = 1 through 10

You can run the query switch (-q) from the main program to get the needed zone and record ids.

**Main Program (cf-dyn-ip-updater.py):**  
It is recommended to set the main program (cf-dyn-ip-updater.py) permissions to 'chmod 750' to prevent unauthorized users from running the command and possibly getting your Cloudflare API Token.

Possible switches:

`-h` or `--help`: Print the help message  
`-q` or `--query`: Display Cloudflare zone ids for use in config file  
`-s` or `--service`: Use this if you are running this as a service  
`-c:` or `--config:`: This will use an alternate configuration file. If omitted the default config file cfauth.ini will be used. Usage example: -c:myconfig.ini  
The query tool will print your zone info to the screen. It also outputs the zone_id and record_id lines so you can copy and paste them into your cfauth.ini file at the end of the output. In order for the query to work you must have a bearer_token configured in [zone_1] of the cfauth.ini file.
<New in V1.0> - the query tool will query zones for any additional configured bearer_tokens in the configuration file.

The service switch will run the tool in an infinite threaded loop. The IP check will be done every (time_wait) seconds as configured in the cfauth.ini file. If the time_wait is not configured the default of 300 seconds (5 minutes) is used. If you are running the tool as a service it is recommended to get a whatismyip API token to prevent your queries from being rate limited or blocked.