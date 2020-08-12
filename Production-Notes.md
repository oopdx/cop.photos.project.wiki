This is a collection of notes about where we are at with the project and what needs to be done.

the production system was running PostgreSQL from the container (openoversight_postgres_1) and the Python application, Flask, and Gunicorn fromthe production directory. To start it, make sure the web container (openoversight_web_1) is stopped an do:

cd /srv/oopdx/OpenOversight
sudo nohup gunicorn -w 4 -b 127.0.0.1:3000 app:app 2>&1 > /srv/oopdx/staging.log &

Couple of things that will be most important right away will be those around how to get the current env boot strapped. Like wrt systems: from LP project code to running on our box. And wrt to app ongoing maint: how to get data in, maintain users, modify settings like email etc.

In terms of maintaining OO All you really need to know is:
1. the directory structure
2. the particular files that you'll need to change for configuration 
3. the utility functions described in specific .py scripts

The directory structure looks more convoluted than it is, for starters, the repo root isn't the top level of the app. The repo actually contains a few distinct components and the app is only one of them. 
> the app root is %REPO_ROOT%\OpenOversight

Most of the other directories are for dev and admin but you probably won't need to use any of them... not regularly anway

The .\database directory has a summary of how the database structure works, which will come in handy if you have to troubleshoot anything in the database. And while we're on that topic, there is something very important you'll want to know about the database: it is bound to the CSRF token in /srv/oopdx/app/config.py . If you change the token you'll break the database. And that file exists in two places: OpenOversight\.env and OpenOversight\app\.env . You can't link the file from one of them to the other; it has to exist as an actual file. It's because gunicorn needs it to pass the env vars to Flask (and that runs in the oo root) but the app itself also needs to harvest dotenv data directly from the file, and it lives in the .\app sub directory

NOTE: you'll also need to sudo bash to get to any of this. the /srv/oopdx directory currently requires elevated privileges. when the production deployment happens, that can go away and the pdx user can take over, but the app needs root privileges to talk to sql instances in a different namespace (i.e. in the container while the app runs native)

that should actually be fixed when the SQLALCHEMY library fixes its compatibility issues with Python 3.8 but as far as I know it's still broken (which is why we're running 3.6 and 3.7; either of them work fine and neither is preferred at this point)

you can actually set *every* environment variable in the .\app\config.py file. The syntax is as follows:
> ENV_VAR_IN_APP_NAME = os.environ.get('ENV_VAR_IN_SYSTEM_NAME', 'a_default_value_(optional)')

the default values are optional. they're used if the system doesn't have an env var by the specified name, or if its null this file shouldn't be used to update the local configuration of the app, though. i'm including all this for context. for actually setting the local configuration, you want to use the .env file that way you don't accidentally over ride an irreplaceable string.... like the CSRF token, for example ;-) Messing up the CSRF token is how we borked the database. 

IF you happen to do that, you don't have to completely panic. there is a way to fix it

In terms of configuration of environment variables: config.py is loaded then .env overrides.  When Flask executes, it loads the .env file and exports all the variables with their assigned values then, when the app loads afterwards, it goes through config.py. for every variable that it needs assigned, it checks to see if there's an assignment. if not it defaults to the value in there

if you wanted to explode the code, it would look like this:

if os.environ.get('SYS_VAR_NAME') is not None:
    PYTHON_VAR_EQUIV = os.environ.get('SYS_VAR_NAME')
else:
    PYTHON_VAR_EQUIV = 'default value'

probably the single most important thing, because it's the most likely shit-hitting-the-fan-scenario.... *if* the database bricks.... first always make sure nobody changed the CSRF token. I would recommend writing it down physically somewhere, even. just to make sure. it's easy to accidently alter that line and not realize it.

 you can quickly find what your config.py and .env settings for a particular var are with less and grep; it filters well. you can also use sed to change values (and when they're unique values, I suggest it.

the easiest way, if you wanted to change, say, the mail server would be something like:
> sed 's/mail.gandi.net/your.newmail.net/g' config.py

keep backups of these files before you change them, though. if anything goes wrong. it takes less than a minute to replace the file with an old copy and restart the environment.

suggestion: make backups of all template, css, and related files files separate from the rest of the application. they're all static, so they can be copied from one rollout to the next. Ideally, all the changes will be merged to the PDX fork for open oversight but this isn't a perfect world, and its easy for someone to go in and change a couple minor things....but after a few tmes of that , it's a very different file and may not have been merged. The html content lives in .\app\templates
the js, css and scss, fonts and images content live in subdirectories of .\app\static

there is a specific css file, index.css, which is a generated file created during build (because it's built for the environment and differs from dev to staging to production....i believe). that index.css file will not be generated by `make dev` unless you run it with sudo. i don't know why.

Cop.Photos is current fork is v 0.5.0 (don't hold me to that, I don't have a github window open atm) but i think switching to the latest STABLE release--i think its 0.4.2--will be a good idea. it reduces a lot of the extra garbage that comes with the package so there's less confusion and there aren't seven ways to do any one thing

you can actually look at the makefile for the specifics of this but know that 'make dev' won't work if you've already run it previously without first doing

> make clean
> make clean_all

make clean will clear the containers out and the config
make clean_all will erase the database (without this particular step, make dev will fail)

if you've made changes to the code (whether its python, the config/env files, html/css, etc.) you'll need to rebuild the containers but you don't want to lose the database.... or you may be rolling out a new production deployment where your database will either be built with no data or will be pre-existing. make build will skip anything having to do with the database. make build basically just clears out the openoversight_web_1 container's .\app folder, drops in all the new versions of the files, and relaunches the container. If you've been responsible and not changed your csrf token, it should bind to the databse without a problem and work.... pretty much right from launch

Cop.photos made a fork on GH, once we get to our production setup and we can call it our first complete release, LPL will gives us our own branch for our fork

#### speaking of containers.....

when we get to that initial production release, we'll probably want to run it in a container and leave the psql instance in a container too it makes backup a lot easier and improves stability and reliability ten fold.

the easiet way to achieve that is going to be with an egg package. i'm not going to worry about digging into that right now... that can be a whole 'nother conversation.... becasue it'll be a *whole* conversation.... lol.... but for right now, it's sufficient to say that we will have our web container, to which we will install the egg package:

python3 setup.py install

in terms of env variables for config for S3, they are:

AWS_ACCESS_KEY_ID=<Access Key>
AWS_SECRET_ACCESS_KEY=<Secret Access Key>
S3_BUCKET_NAME=openoversight-pdx
AWS_DEFAULT_REGION=us-west-2

I don't believe that bot user will go away in the event that my IAM account is disabled or removed, but I'm not entirely sure about that. If it ever does need to be recreated, you want to create an IAM account with both a password and a key pair for login.

TODO: right now, the systemd service isn't configured to auto start.... so you'll need to start the application manually in the event of a reboot or crash. to do this, you'll want to do:

> $ sudo bash
> # cd /srv/oopdx
> # gunicorn -w 4 -b 127.0.0.1:3000 app:app 2>&1 | tee <logfile> &

The -w 4 is the number of worker processes.

if you login to the web container, you'll notice the app itself actually lives in /usr/src/app/OpenOversight/app

#### Database setup
right now, the database the site is running on is the dev database. We've already stripped all the sample data from it. but it's not going to be the one you'll want to use permanently. for a couple reasons. first, its terribly insecure. We need to fix this.

you can use system users with md5/pam authentication, you can have sql-only users in the pg_users table, and you can have defined accounts in the .config for psql called "trust" accounts... they're basically service accounts that don't require a password because you *want* your database to get pwned

As promised, also, well made this project workspace on GitHub:

https://github.com/oopdx/OpenOversight/projects/1

it's setup so we can keep a running record of questions as they come up and make sure they get handled instead of just forgotten in the jumble
