1. Create a file within `nbgrader_to_canvas/` with the route name
2. Copy the code from an existing route into this file (see xml.py for an example)
3. Replace the copied route code with your own code
4. Register the route within `__init__.py` by following the pattern below the comment `# routes`. You'll want to import your route and then call the method `app.register_blueprint(<IMPORTED ROUTE>)`




