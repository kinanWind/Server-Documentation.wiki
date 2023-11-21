# What has been done until now

We have the new server, named Cloud1 which already has:

- The web server up and running.
- The database server properly configured, but not yet populated.
- The firewall properly configured.
- A virtual user that holds the PHP5 (current "old" code running on user.logic/user.wind) installed on a virtual host and running fine under [u5.logicenergy.com](http://u5.logicenergy.com/).
- A virtual user that holds the PHP7+ (new refactored code) installed on a virtual host and running fine under [u7.logicenergy.com](http://u7.logicenergy.com/) & [data.logicenergy.com](http://data.logicenergy.com/) (the new code is splitted in two domains for security reasons).
- A proof of concept that allows us using apache proxy services to redirect transparently calls to user.logic/wind into u5 or u7 domains. This is to avoid downtimes due to DNS changes, caches ...etc.
- A proof of concept of restoring the user.logic database into Cloud1, which main reason is to copy the bulk of the multiple data tables that we have (that are around 200Gb).
- Post restoration database integrity was successfully checked. No compatibility problems with old 5.5 and Cloud1 5.7 versions of MySQL.


# What is the current situation?

- u5.logic & data.logic working ok. Will require some minor code updates from latest "current" production changes.
- u7.logic working ok. Will require some minor code updates as well.
- Cron scripts are copied to Cloud1 and ready to be run. In the meantime, old cron scripts are still running.


# What is the final condition we're seeking to achieve?

- u5.logic (PHP5 code on Cloud1) running with the production database running also on Cloud1.


# What's left to be done:

- Finish the SQL scripts that will "cut clean" and copy the final chunks of big data tables as well as the normal database tables (users, devices, etc...).
- Restore (again) the user.logic database into the virtual MySQL instance on Cloud1 to get the final big data tables.
- Copy this restoration from the virtual instance into the final MySQL 5.7. (these two jobs will take around 1 day each).
- Make the data cut on the big data tables (do it during the previous step to save time).
- Create the final production database structure on Cloud1.
- Stop crons on user.logic, enable crons on Cloud1 (still pointing to user.logic domains).

Then, this will be the "last steps" and they need to be done almost simultaneously.

- Copy the "last chunk" of data from user.logic into Cloud1.
- At the same time, also copy the normal tables (users, devices, etc...) into Cloud1.
- Enable the proxy server on user.logic to point to [u5.logicenergy.com](http://u5.logicenergy.com/) (no DNS change required)

At this point we should have user.logic / user.windcrane pointing to Cloud1 server PHP5 code running smoothly with code and data into Cloud1.
main.logic (user.logic/user.wind) would only act as Proxy server to transparently send requests from the old server to the new.

After we check everything is okay:
- Create and activate user.logic / user.windcrane virtual hosts on Cloud1
- Change the DNSs of this two domains to point to Cloud1

Finally, after we have the full PHP5 running:
- Modify and activate the user.logic/user.windcrane domains to point to PHP7 virtual host