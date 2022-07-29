# Installing locally

## Prerequisites

Make sure you have the following software installed onto your machine:
- docker
- docker-compose

## Installation

1. Download the git repository using `git clone https://github.com/ucsd-ets/nbgrader-canvas-lti-oauth-flask.git` and navigate to it.
2. Create a `.env` file and fill in details listed below: 

```
export CANVAS_SSO_USERNAME=
export CANVAS_SSO_PASSWORD=
# https://ucsd.test.instructure.com or https://canvas.ucsd.edu
export CANVAS_BASE_URL=
# from developer keys page
export OAUTH2_ID=
# the key for the developer key ID above
export OAUTH2_KEY=
# if localhost development, http://localhost:5000/oauthlogin 
export OAUTH2_URI=
export SELENIUM_OAUTH2_ID=
export SELENIUM_OAUTH2_KEY=
export SELENIUM_OAUTH2_URI=
# see https://github.com/ucsd-ets/nbgrader-canvas-lti-oauth-flask
export LTI_CONSUMER_KEY=
export LTI_SHARED_SECRET=
export SECRET_KEY=
# postgres db connection info; used instead of original repo's sqlalchemy 
export DATABASE_URI=
```

Contact **Paul Jamason** or **Wesley Uykimpang** for key values.  Make sure to include .env in your root directory .gitignore file (it should be there already).

3. Within the root of the project, run the command `./scripts/populate-mocks.sh <USERNAME>`. replace `<USERNAME>` with your username on its-dsmlp-fs01.ucsd.edu. You will need to be on the vpn.
4. No longer required since .env files are read automatically: (_Set the environment by running the command `source environment`_)
5. Start the containers with the command `docker-compose up --build` Use the command `docker-compose up --build -d` to run containers in background and use the command `docker-compose down` to shutdown containers when done.  
6. To see log output for the flask application when running containers in the background, use `docker logs --follow nbgrader-canvas-lti-oauth-flask_web_1`

Note that `docker-compose up` runs the CMD statement in Dockerfile: start-flask.sh (this waits for postgresdb to start, then starts flask).  If you make a change to other scripts, such as init-flask.sh, you'll need to do shutdown and rebuild.

# Installing into development cluster

(TODO)

# Installing into production cluster

You can deploy onto the production cluster through helm:
`sudo helm install -f values.yaml nb2canvas-chart ./`, where you fill in values.yaml with your own information. Once all pods are running, you should be good to go!