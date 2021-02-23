# Installing locally

## Prerequisites

Make sure you have the following software installed onto your machine:
- docker
- docker-compose

## Installation

1. Download the git repository using `git clone https://github.com/ucsd-ets/nbgrader-canvas-lti-oauth-flask.git` and navigate to it.
2. Create a settings.py file in the nbgrader_to_canvas dir based off the settings.py.template file at the root of this project
3. set configClass = 'nbgrader_to_canvas.config.DevelopmentConfig'
4. Modify the `DATABASE_URIS` variable to point to the local postgres container. Follow the example below (you'll need to modify the strings: dev, mypassword, and test if any of the settings for postgres change within the docker-compose.yaml file)

```
DATABASE_URIS = {
    'DevelopmentConfig': 'postgresql://dev:mypassword@postgres/test',
    'Config': 'postgresql://dev:mypassword@postgres/test',
    'BaseConfig': 'postgresql://dev:mypassword@postgres/test',
    'TestingConfig': 'postgresql://dev:mypassword@postgres/test'
}
```

4. Set `oauth2_uri` to `http://localhost:5000/oauthlogin`
6. Within a terminal, run the command `docker-compose up --build` at the root of this repo. This will start up a postgres & flask docker containers. 
7. Access the application by navigating to localhost:5000 in your browser

## After configuring developer keys and LTI in canvas (ask Paul Jamason)

1. Set `oauth2_id` and `oauth2_key` to match the developer key values used for the LTI 


## SSHing to docker containers

1. Run the command `docker ps`
2. Copy the "Container ID" of the container you'd like to SSH to
3. Run the command `docker exec -it <CONTAINER_ID> /bin/bash` to SSH to it

# Installing into development cluster

(TODO)

# Installing into production cluster

(TODO)