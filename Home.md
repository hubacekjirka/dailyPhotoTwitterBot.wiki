Welcome to the dailyPhotoTwitterBot wiki!


## Installation
Install Docker (tested on 2.1.0.1 community edition)

Clone this repository using `git clone https://github.com/hubacekjirka/dailyPhotoTwitterBot.git`

Rename config_example.py to config.py and insert your Twitter API keys

Navigate to the folder with the Docker file and build the container using `docker build . --tag hubacekjirka/photooftheday`
During the build process, Docker pulls an Ubuntu 18.04 docker image from the Docker Hub, installes required system and Python packages.

## Running the docker image
The container is launched by the docker run command:
`docker run --volume /pathToThePhotosFolder/photos:/app/src/photos -it hubacekjirka/photooftheday`

`--volume` parameter tells docker to mount local filesystem folder in the container's folder. The bot expects _backlog_ and _usedPhoto_ folders to be contained in the photos folder.

Currently, the docker container starts SH shell and bot needs to get executed manually by running `python3 tweet.py`