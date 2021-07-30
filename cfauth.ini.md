The cfauth.ini file contains the config used to access the CloudFlare API.

The [global] section has the time_wait setting in seconds.  This is used for the wait time between queries when running as a service or daemon.

The [mail] section is used for sending emails when the IP has been updated.  This currently does now work.
The enable setting should be either N or Y and enables sending emails or not

The [whatismyip] section is for anyone using whatismyip.com for doing IP checks.  It has only one setting that has your API Key

The zone sections [zone_1], [zone_2], ... [zone_5] stores the configuration settings for the zones you want to update.  The settings need your CloudFlare zone_id, record_id, and bearer_token.  bearer_token is your API_Token for CloudFlare.
You should only have a [zone_X] section if being used.

You can run the query switch (-q) to get the needed zone and record ids.