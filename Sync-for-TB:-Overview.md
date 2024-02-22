Welcome to the Sync-for-TB wiki!

This addon can/will sync selected Thunderbird items (currently tags) to a central database. The tags are attached to the primary email address of the email accounts, so this must be identical in all TB instances.

By connecting several Thunderbird installations to this database, all will provide the same items.

Your data can be automatically replicated to and from the central database. So keeping network latency in mind, all Thunderbird installations can always be in sync. 

The central database can be a commercial service (such as Cloudant by IBM), or it can be installed individually on your PC or server (at minimum for Windows, Linux, Mac). To me, this installation seems easier than to try NextCloud or similiar.

# Database Installation

Download Apache CouchDB from https://couchdb.apache.org/#download and install to your computer/server.

Set administrator user and password. More settings will be described in a later version of this wiki.
You may need to open port 5984 in yor firewall, in order to access the database from other computers. For http access, only do this in your private network or using VPN, because data will not be encrypted.

More info on https access will follow.

# Setting up in Thunderbird

Install the addon (Extra->addons, search on addons.thunderbird.net or use cog wheel-> install from file).
Next, open its options tab (Extra->addons, click the wrench icon next to the addon name).

Set database name with user/password as indicated, connect, then load the Thunderbird items into the database inside the addon. This database will be synced or continously replicated to the central database.

Next, you can choose a one-time sync or a continous replication. Even if you go offline, it will be automatically synced once you go online again. But beware, if items have changed both in your TB and in the central database, there might be a sync conflict, and it is unclear which version "wins".

# Issues/Bugs

If you have problems, please enter an issue here: https://github.com/opto/sync-for-TB/issues
