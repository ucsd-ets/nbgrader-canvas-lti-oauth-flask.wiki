# Installing locally

## Prerequisites

Make sure you have the following software installed onto your machine:
- docker
- docker-compose

## Installation

1. Download the git repository using `git clone https://github.com/ucsd-ets/nbgrader-canvas-lti-oauth-flask.git` and navigate to it.
2. Create a `environment` file and fill in details listed below: 

```
export CANVAS_SSO_USERNAME=
export CANVAS_SSO_PASSWORD=
export CANVAS_BASE_URL=
export OAUTH2_ID=
export OAUTH2_KEY=
export OAUTH2_URI=
export SELENIUM_OAUTH2_ID=
export SELENIUM_OAUTH2_KEY=
export SELENIUM_OAUTH2_URI=
export LTI_CONSUMER_KEY=
export LTI_SHARED_SECRET=
export SECRET_KEY=
export DATABASE_URI=
```

Contact **Paul Jamason** or **Wesley Uykimpang** for key values

3. Within the root of the project, run the command `./scripts/populate-mocks.sh <USERNAME>`. replace `<USERNAME>` with your username on its-dsmlp-fs01.ucsd.edu. You will need to be on the vpn.
4. Set the environment by running the command `source environment`
5. Start the containers with the command `docker-compose up --build` Use the command `docker-compose up --build -d` to run containers in background and use the command `docker-compose down` to shutdown containers when done.

# Installing into development cluster

(TODO)

# Installing into production cluster

(TODO)