The app is mainly divided into different modules:
* HTML module
* CSS modules
* JavaScript modules

### HTML modules
index.htm is the only HTML file in project. It is the application entry point.
### CSS module
1. index.css - defines all application CSS styles.
2. base.css - defines common styles.
### JavaScript modules
1. app.js creates an instance of the todo app using  Model, View and Controller.
2. Model.js defines the core functionality and data. 
3. view.js defines templates and methods for displaying the information to the user.
3. Controller.js defines methods for handling the input from the user.
### Additional modules and helpers
1. store.js delivers sample data storage solution
2. template.js delivers template function to display list items, change button states, escape characters
3. helpers.js deliver helper functions for DOM elements - querying, wrapping, delegating events
### Controller
* Type:

Function constructor to generate an object instance of controller.
* Parameters:

model object The model instance and 
view object The view instance.

* Methods:
1. setView