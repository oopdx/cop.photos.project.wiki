#Dev Environment Setup

Setting up the dev environment (or resetting the dev environment)

- docker
- docker-compose
- git
- python3 (currently, python 3.8 isn't supported; use 3.6 or 3.7; fix should be merged in soon)
- pip3
- nginx
- all additional dependencies can be loaded from the requirements.txt and dev-requirements.txt files, run `pip3 install -r requirements.txt`

Once all dependencies have been satisfied, you can try to build the test environment with `make dev`. Some errors that have been encountered in the PDX deployment:

1. You may receive an error about your UID, or some files are missing. The OpenOvervsight app deploys to the container under the UID of the user who runs the make. This might result in problems with permissions for copying some of the app data to the container, or in building the dev environment. There are two workarounds run make dev with sudo ormanually specify UID and copy any missing data.