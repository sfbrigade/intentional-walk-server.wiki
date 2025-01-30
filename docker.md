# Docker hints and useful notes

## Upgrading major version of DB containers

On an infrequent basis, the version of Postgres that we use for the server will need to be upgraded.  It's as simple as upgrading the image in docker-compose.yml from "image: postgres:14" to "image: postgres:15" (as an example).  However, if you attempt to just run ```docker-compose up``` after bumping the version, you will encounter an error like this:

```text
Attaching to coverage-1, db-1, server
db-1        | 
db-1        | PostgreSQL Database directory appears to contain a database; Skipping initialization
db-1        | 
db-1        | 2025-01-30 02:53:30.010 UTC [1] FATAL:  database files are incompatible with server
db-1        | 2025-01-30 02:53:30.010 UTC [1] DETAIL:  The data directory was initialized by PostgreSQL version 14, which is not compatible with this version 15.10 (Debian 15.10-1.pgdg120+1).
db-1 exited with code 1
server      | bin/init: line 12: db: Name or service not known
server      | bin/init: line 12: /dev/tcp/db/5432: Invalid argument
server      | bin/init: line 12: db: Name or service not known
server      | bin/init: line 12: /dev/tcp/db/5432: Invalid argument
```

So, you will need to first delete the DB volume before continuing.

```bash
# find the correct volume name.
docker volume ls -f name=postgres
```

Output will look something like this:

```text
$ docker volume ls -f name=postgres
DRIVER    VOLUME NAME
local     aeiclouddocker_postgres-data
local     intentional-walk-server_postgres-data
local     mvp_postgres-data
```

The name that you want will/should contain **intentional-walk** in the name.  In the above example the name is:
**intentional-walk-server_postgres-data**

You'll need to remove that volume and then try docker-compose again.

```bash
# make sure services are down
docker-compose down

# ok, now remove the volume
docker volume rm intentional-walk-server_postgres-data

# double check to make sure the volume name does NOT appear 
docker volume ls -f name=postgres
```

Now you can up the docker containers again

```bash
docker-compose up
```

```text
[+] Running 5/5
 ✔ Network intentional-walk-server_default         Created                                                                                                                                                         0.1s 
 ✔ Volume "intentional-walk-server_postgres-data"  Created                                                                                                                                                         0.0s 
 ✔ Container intentional-walk-server-db-1          Created                                                                                                                                                         0.2s 
 ✔ Container intentional-walk-server-coverage-1    Created                                                                                                                                                         0.2s 
 ✔ Container server                                Created                                                                                                                                                         3.0s 
Attaching to coverage-1, db-1, server

...

db-1        | 2025-01-30 03:17:08.866 UTC [63] LOG:  database system was shut down at 2025-01-30 03:17:08 UTC
db-1        | 2025-01-30 03:17:08.877 UTC [1] LOG:  database system is ready to accept connections
db-1        | 2025-01-30 03:17:09.253 UTC [68] FATAL:  database "iwalk" does not exist
server      | CREATE DATABASE
server      | Operations to perform:
server      |   Apply all migrations: admin, auth, contenttypes, home, sessions
server      | Running migrations:
server      |   Applying contenttypes.0001_initial... OK
server      |   Applying auth.0001_initial... OK
...
```

Once this is complete, the server should be up and running and you'll be able to get to the admin [the Django admin](http://127.0.0.1:3000/admin/login/?next=/admin/login).

NOTE: Your previous admin user will no longer exist at this point.
Here's how to recreate your admin login

```bash
docker-compose exec server bash -l

# you'll now be at a bash prompt
python manage.py createsuperuser

# now type in your preferred username, email address, password

# once you see the message, "Superuser created successfully", type in "exit" to leave the container's server's bash shell.
exit
