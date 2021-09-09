# Developer overview

## Get new developer set up 
1. Enroll developer in datahub, datahub-x test-nbgrader course
2. Make developer an admin in datahub, datahub-x so they can act as grader-test-01 and see the formgrader (nbgrader UI)
3. Enroll developer as a teacher (TODO: test as TA) in Canvas Caliper events testing in canvas.ucsd.edu and test.ucsd.instructure.com
4. Note that prod will overwrite test the third saturday of each month

## Developer resources
1. nbgrader gradebook API for fetching grades from jupyterhub: https://nbgrader.readthedocs.io/en/stable/api/gradebook.html
2. Canvas REST API for retrieving/inserting info in canvas.ucsd.edu: https://canvas.instructure.com/doc/api/index.html
3. Canvas REST API python wrapper library: https://github.com/ucfopen/canvasapi/tree/master
4. Learning Tools Interoperability (LTI) is how this application is integrated with Canvas: https://www.imsglobal.org/activity/learning-tools-interoperability


# Developing locally

1. Follow (https://github.com/ucsd-ets/nbgrader-canvas-lti-oauth-flask/wiki/Installation) "Installing locally" documentation
2. Create a git branch for your code and check it out
3. Attach a code editor to the running nbgrader-canvas-lti-oauth-flask_web_1 container. See https://code.visualstudio.com/docs/remote/containers for how to do this in Visual Studio Code
4. Create either an end-to-end (canvas/nbgrader interaction tests) or integration test (nbgrader_to_canvas app only tests) for your route, depending on what you're trying to do within tests/e2e or tests/integration, respectively. Copy boiler plate code within the respective directories to see examples on how to write tests.
5. Define how you want your route to perform within the test
6. Start modifying the code to create your route. See https://github.com/ucsd-ets/nbgrader-canvas-lti-oauth-flask/wiki/Registering-a-new-route for more info on how to do this
7. Test your code by running the command `pytest` within the nbgrader-canvas-lti-oauth-flask_web_1 container. To run a specific type of test, use `pytest tests/integration` or `pytest/e2e`
8. If all tests pass and your code works as expected, commit and push your git branch to the github repository. Create a pull request to master.

## Troubleshooting

1. View the logs for your flask web application container:

`docker logs --follow  nbgrader-canvas-lti-oauth-flask_web_1`

2. Enter the flask web application container

`docker exec -ti nbgrader-canvas-lti-oauth-flask_web_1 /bin/bash`

3. If getting a JSONDecodeError when launching the app, with an LTINotInSession exception, enter your postgres container and shell and delete entries from the user table:

`docker exec -ti nbgrader-canvas-lti-oauth-flask_postgres_1 /bin/bash`

`psql --host postgres --port 5432 -U dev`

`\c test`

`delete from users`

4. If getting an SQLAlchemy error, confirm that your assignment_match database table in the postgres db is consistent with the application code.  Another developer may have changed the tables.  Follow the first three commands in step 3 above, then `\d assignment_match` to describe the table 

5. If something internal is not working but it is not redirecting you to the error page, you can manually set the url to `/open` to see if any errors have been logged. If nothing is there then try to test that the circuit breaker is working. Keep in mind that anything wrapped with the circuit breaker will have to fail at least once to open the circuit, then another time for the fallback function to redirect the user to the error page. If the program breaks if the component fails once, then use a use a `try` instead if possible.

# Developing within the development cluster

## Open a session at its-dsmlpdev-fs01.ucsd.edu

1. You can use Visual Studio Code's remote SSH function to do this, or just edit the files directly by SSHing to it `ssh <username>@its-dsmlpdev-fs01.ucsd.edu`.
2. git repository is located at /export/apps/nbgrader-canvas-lti-oauth-flask

## Open an SSH session at its-dsmlpdev-master2.ucsd.edu

1. Follow the logs for the nbgrader-canvas pod by running the command `kubectl logs -n jhub $(kubectl get pods -n jhub | grep flask | cut -d ' ' -f1) -f`

## Start developing

1. Edit the files on its-dsmlpdev-fs01 from step 2 (Open a session at its-dsmlpdev-fs01.ucsd.edu). These changes should propagate to datahub-x-dev.ucsd.edu. You'll be able to see the changes within the logs if the flask app successfully updates
2. If the flask app doesn't update itself to incorporate your latest changes, run the command `kubectl delete pod $(kubectl get pods -n jhub | grep flask | cut -d ' ' -f1) -n jhub --force --grace-period=0` to forcibly restart it.
