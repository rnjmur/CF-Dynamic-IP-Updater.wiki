Instructions:

To run the program you need:  
Python 3.8 or newer  
Python requests module
Cloudflare Global API Token

To install the requests module for python do the following:  
"pip install requests"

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



It is recommended to set the main program (cf-dyn-ip-updater.py) permissions to 'chmod 750' to prevent unauthorized users from running the command and possibly getting your Cloudflare API Token.

Possible switches:

-h or --help: Print the help message
-q or --query: Display Cloudflare zone ids for use in config file
-s or --service: Use this if you are running this as a service
-c: or --config:: This will use an alternate configuration file. If omitted the default config file cfauth.ini will be used.
The query tool will print your zone info to the screen. It also outputs the zone_id and record_id lines so you can copy and paste them into your cfauth.ini file at the end of the output. In order for the query to work you must have a bearer_token configured in [zone_1] of the cfauth.ini file.
<New in V1.0> - the query tool will query zones for any configured bearer_tokens in the configuration file.

The service switch will run the tool in a loop. The IP check will be done every (time_wait) seconds as configured in the cfauth.ini file. If the time_wait is not configured the default of 300 seconds (5 minutes) is used. If you are running the tool as a service it is recommended to get a whatismyip API token to prevent your queries from being rate limited or blocked.