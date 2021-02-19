# Installing locally

## Prerequisites

Make sure you have the following software installed onto your machine:
- docker
- docker-compose

## Installation

1. Download the git repository using `git clone https://github.com/ucsd-ets/nbgrader-canvas-lti-oauth-flask.git`
2. Within a terminal, run the command `docker-compose up --build`. This will start up a postgres & flask docker containers. 
3. Access the application by navigating to localhost:5000 in your browser

## SSHing to docker containers

1. Run the command `docker ps`
2. Copy the "Container ID" of the container you'd like to SSH to
3. Run the command `docker exec -it <CONTAINER_ID> /bin/bash` to SSH to it

# Installing into development cluster

(TODO)

# Installing into production cluster

(TODO)