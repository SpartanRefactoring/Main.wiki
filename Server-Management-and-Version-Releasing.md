When downloading the Spartan Refactoring plugin from the Eclipse marketplace, the user is contacting a server at the Technion computer sciences faculty. This server require maintenance, and the developers should contact it upon version releasing. That happens automatically when committing to the Spartan Update Site project using a web-hook.

## How to release a new version?
Look at readme in the [Spartan Update Site](https://bitbucket.org/mittelmania/spartanupdatesite) project.

## How to update plugin's description at the Eclipse marketplace?
Connect to user `mittelman@cs.technion.ac.il` in the Eclipse marketplace online site, then edit Spartan Refactoring project as you will.

## How to maintain the server?
* Server: ssdl-mit.cs.technion.ac.il
* Users: you should ask an admin to register you as a new user in the server in order to access it properly.
* Add a new user (for admins): `sudo adduser <user name>`.
* Root user: `sudo user linux`.
* Spartan Refactoring files: `cd /var/www/html/spartan`.
* Secret key for server: in bitbucket project webhook.

Current admin: [Ori Roth](https://github.com/OriRoth)