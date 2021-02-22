# Application Architecture

## nbgrader_to_canvas/ 

Where all the application code lives

Besides `__init__.py` & `utils.py`, all other files within this directory are various routes.

### __init__.py

- Initialize the flask application
- Start the database
- register routes

### utils.py

Utility functions go here, like decorators for validating users

