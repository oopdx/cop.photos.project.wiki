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

```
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

# Deployment to Production

Deploying to production is a multi-stage process that requires first configuring the host machine with the correct development platform, then constructing the database and, finally, deploying the actual OpenOversight application. An outline of this process is as follows:

I. Configuring the host machine  
    A. Install dependencies  
       - _python, pip, flask, gunicorn, nginx, postgresql_  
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
