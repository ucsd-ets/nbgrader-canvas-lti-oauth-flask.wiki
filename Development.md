# Developing locally

1. Follow installing locally documentation
2. Attach a code editor to the running web-flask instance. See https://code.visualstudio.com/docs/remote/containers for how to do this in Visual Studio Code
3. Start modifying the code to meet requirements

# Developing within the development cluster

## Open a session at its-dsmlpdev-fs01.ucsd.edu

1. You can use Visual Studio Code's remote SSH function to do this, or just edit the files directly by SSHing to it `ssh <username>@its-dsmlpdev-fs01.ucsd.edu`.
2. git repository is located at /export/apps/nbgrader-canvas-lti-oauth-flask

## Open an SSH session at its-dsmlpdev-master2.ucsd.edu

1. Follow the logs for the nbgrader-canvas pod by running the command `kubectl logs -n jhub $(kubectl get pods -n jhub | grep flask | cut -d ' ' -f1) -f`

## Start developing

1. Edit the files on its-dsmlpdev-fs01 from step 2 (Open a session at its-dsmlpdev-fs01.ucsd.edu). These changes should propagate to datahub-x-dev.ucsd.edu. You'll be able to see the changes within the logs if the flask app successfully updates
2. If the flask app doesn't update itself to incorporate your latest changes, run the command `kubectl delete pod $(kubectl get pods -n jhub | grep flask | cut -d ' ' -f1) -n jhub --force --grace-period=0` to forcibly restart it.
