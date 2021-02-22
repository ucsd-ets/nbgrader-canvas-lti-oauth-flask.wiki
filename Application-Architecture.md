# Application Architecture

## nbgrader_to_canvas/ 

Where all the application code lives

All other files besides `__init__.py`, `utils.py`, and `config.py`, within this directory are various app routes, (e.g. /xml, /launch).

Place your `settings.py` file within this directory. See `settings.py.template` for an example and read through the `README.md` for more info

### __init__.py

- Initialize the flask application
- Start the database
- register routes

### utils.py

Utility functions go here, like decorators for validating users

### config.py

Stored settings for flask
