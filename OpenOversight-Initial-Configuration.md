# Dev Environment Setup

## Prerequisites
Setting up the dev environment (or resetting the dev environment)

- docker
- docker-compose
- git
- python3 (currently, python 3.8 isn't supported; use 3.6 or 3.7; fix should be merged in soon)
- pip3
- nginx
- all additional dependencies can be loaded from the requirements.txt and dev-requirements.txt files, run `pip3 install -r requirements.txt`

## Known Issues
Once all dependencies have been satisfied, you can try to build the test environment with `make dev`. Some errors that have been encountered in the PDX deployment:

- *UID-Related Errors:* The OpenOvervsight app deploys the dev environment to a Docker container under the UID of the user who runs the make. This might result in problems with permissions for copying some of the app data to the container, or in building the dev environment full stop. There are two workarounds: run make `dev with` as root (or with sudo), or manually specify UID and create the missing directory and files. While neither is ideal, using root privileges to build the dev environment has shown to be preferable for reducing time-to-live and preserving integrity between the development and production environments.
- *Database Errors:* When rebuilding the development environment, `make` will fail if the dev database is already made and populated with the sample data. In order to clear all the data to rebuild the dev environment, including the database, before running `make dev`, you will need to:

```sh
# stop the dev environment
$ sudo make stop
# clean the filesystem data from the dev environment
$ sudo make clean
# and empty the database
# sudo make clean_all
#
# then you can build a fresh dev environment
$ sudo make dev
```

The database is tied to the CSRF token. Changing the token will break the connection with the database and it will need to be rebuilt in a new environment initiated with the new token. Storing a copy of the token whe the database gets backed up is a good idea.

# Deployment to Production

Deploying to production is a multi-stage process that requires first configuring the host machine with the correct development platform, then constructing the database and, finally, deploying the actual OpenOversight application. An outline of this process is as follows:

```
I. Configuring the host machine  
    A. Install dependencies  
        - python, pip, nginx, postgresql  
    B. Create application user  
        1. User must be in sudo group  
        2. User must have home directory  
II. Configuring the database  
    A. Setup database user  
        - Same name as the application user created in I.B.  
        - Authenticate against database, not with PAM  
        - Role must have createdb, createrole, replication  
    B. Create the database  
        - Set the database user as the owner  
III. Configuring the OpenOversight application  
    A. Create deployment directory  
        - We are using /srv/oopdx/  
    B. Build and activate the Flask virtual environment  
        - Virtual environment lives in /srv/oopdx/OpenOversight  
        1. Note the followning directories (for systemd service; adjust as necessary)  
IV. Launching OpenOversight  
V. Post-deployment configuration  
```

## Configure the host

### Install required software, libraries, and frameworks

At a minimum, your host machine will need to have [nginx](https://nginx.org), [Python >=3.6](https://www.python.org), [Pip3](https://pip.pypa.io/), and [PostgreSQL](https://www.postgresql.org).

> #### A Note About Python 3.8
> Python 3.8 currently has a compatibility error with SQLAlchemy and will cause problems with OpenOversight.
> This is a known issue and a solution is being sought.

### Create a user for OpenOversight

Creating a system user for OpenOversight allows us to run the application without needing to escalate privileges. Because the service opens a door, however obfuscated to the outside world, to system-level services, it is essential for ensuring security that the application not run with administrative or superuser privileges. This account will also be used as the service account in PostgreSQL that the application will use to communicate with the database. Database user creation is covered in more detail later.

Your OOPDX user should have a home directory and be added to the sudo group (for application maintenance, etc.). There should also be a pdx group in the system that your user will need to be added to. Creating a system user does not create and add them to this group. The pdx group will need to be created before the user can be added to it, and it cannot be a system group as you will want to add all users involved in the OOPDX development and deployment to it.

```
$ sudo addgroup pdx 
$ sudo adduser --system --home /home/pdx pdx
$ sudo usermod -aG sudo,pdx pdx
```

## Configure the PostgreSQL database

You'll need to create an account on your PostgreSQL server for the application to use. This will need to be a privileged account, and will need LOGIN, CREATEROLE, CREATEDB, and REPLICATION. Set a password, too.

> This account should be given the same username that you gave the system user previously for later configuration of MD5 authentication. For now, we will use SQL pass authentication. This can be changed in the PostgreSQL config file later; see the documentation for PostgreSQL.

Once the database user is created, a database for the application will need to be created and this user will need to be given ownership of the database.

```
psql=# CREATE ROLE pdx LOGIN CREATEROLE CREATEDB REPLICATION PASSWORD 'yourpasswordstringgoeshere';
psql=# CREATE DATABASE openoversight-pdx OWNER pdx;
```

## Configure the OpenOversight application

The OpenOversight application will need to be configured before it can function in a production environment.

### Set the environment variables

Configuration of the OpenOversight environment is done primarily with environment variables, which can be set in the file `%OPENOVERSIGHT_REPO_ROOT%\OpenOversight\.env`. Many of these variables are self explanatory but details for each follow for clarity.

#### Required environment variables

These environment variables are required. If they aren't defined, the best case scenario is a lack of functionality. More likely, the application will simply fail to run. The required environment variables are:

**SECRET_KEY**  
This key can be any combination of alphanumeric characters without spaces or special symbols, and should be set before deploying to production.

**AWS_ACCESS_KEY_ID**  
lorem ipsum

**AWS_SECRET_ACCESS_KEY**  
lorem ipsum

**AWS_DEFAULT_REGION**  
lorem ipsum

**S3_BUCKET_NAME**  
lorem ipsum

**SQLALCHEMY_DATABASE_URI**  
lorem ipsum

#### Optional environment variables

There are some additional environment variables that can be set for extended configuration. Most of these will not affect any functionality of the application (with the exception of the SMTP mail server settings; without these values set, the application will be unable to send mail for, eg., user account registration).

**MAIL_SERVER**  
lorem ipsum

**MAIL_PORT**  
lorem ipsum

**MAIL_USE_TLS**  
lorem ipsum

**MAIL_USERNAME**  
lorem ipsum

**MAIL_PASSWORD**  
lorem ipsum

**OO_MAIL_SUBJECT_PREFIX**  
lorem ipsum

**OO_MAIL_SENDER**  
lorem ipsum

**OFFICERS_PER_PAGE**  
lorem ipsum

**USERS_PER_PAGE**  
lorem ipsum